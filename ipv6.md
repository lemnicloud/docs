# IPv6

Cells reach IPv6 destinations on the internet through NAT66 on their runner, the same way they reach IPv4 ones today. Each cell gets a private (ULA) address on its routed platform link, and pf translates it to the host's IPv6 address on the way out.

This covers **outbound IPv6 from cells and builds** only. The rest stays IPv4:

- **The edge reaches cells over IPv4.** Serving customers over IPv6 is kproxy listening on an IPv6 address, which doesn't involve cells.
- **Private networks stay IPv4** (see [networks.md](networks.md)). IPv6 ranges for them are a separate decision.
- **Hosts talk to each other over IPv4** on `wg0`.

## Why NAT

- **It works with any host.** A runner needs only one IPv6 address. Many cloud machines get a single address, or a /64 that is on-link rather than routed to them. Giving each cell a public address would need a routed prefix, or NDP proxying.
- **One stable egress address.** Cells change address on every deploy, but traffic always leaves from the host's address, which is what customers put on allowlists. It matches IPv4, including the planned static egress IP per namespace.
- **Nothing changes in the isolation model.** Cells stay unreachable from outside, and the same pf rules decide what they can reach.

Considered and not chosen:

- **Public addresses per cell** (routed prefix): needs a prefix per host, and addresses change with every deploy, so allowlists don't work.
- **NPTv6** (`ipfw nptv6`): stateless 1:1 prefix translation, so it also needs a prefix per host, and it would add ipfw next to pf.

## Address plan

The platform's IPv6 prefix is **`fd00:b1e5:5ed::/48`**, (`fd00:b1e5:05ed::/48` written out), a ULA prefix fixed for the platform, like `100.64.0.0/10` for IPv4. It is the same on every host. It never leaves a host: NAT replaces it before any packet reaches the outside.

RFC 4193 asks for a random global ID, so that sites which later connect their networks don't collide. This prefix is chosen rather than random, which is fine here: it is never routed to or from another site. It only matters if something a runner must reach uses the same /48, such as a LAN, which is unlikely. Common home-router ULAs like `fd00::/64` are `fd00:0:0::/48` and don't overlap it.

| Range | Use |
|---|---|
| `fd00:b1e5:5ed:<n>::/64` | Runner `n`'s cells, where `100.(96 + n/256).(n % 256).0/24` is its jail subnet |
| `/127` per jail inside it (RFC 6164) | Jail index `i`: host side `::<2i>`, jail side `::<2i+1>` |

The numbers are the IPv4 ones, written in hex. Runner 1 (`100.96.1.0/24`), jail index 11:

```
IPv4  host 100.96.1.22/31            jail 100.96.1.23/31
IPv6  host fd00:b1e5:5ed:1::16/127  jail fd00:b1e5:5ed:1::17/127
```

The runner derives everything from its `jail_subnet` and the jail index, so **the backend stores and assigns nothing new**. 8,192 runner subnets fit in the 16 bits of the subnet ID, and 126 jails fit in a /64 many times over.

Tenants may not use `fd00:b1e5:5ed::/48` once networks accept IPv6 ranges.

### Why a /127 per jail

- **It's the IPv4 design.** The platform link is a routed point-to-point link with exactly two ends, the host and the jail, like the /31. With nothing else on the link, `urpf-failed` works the same way, and the jail's address is a function of its index.
- **RFC 6164 recommends /127 for point-to-point links.** The usual /64 is for links where hosts configure themselves with SLAAC. Cell addresses are static, so nothing on the link needs a /64.
- **A /64 per jail wouldn't fit the plan.** A runner would need a /56 (256 /64s for its 126 jails), and a /48 holds only 256 of those. The IPv4 plan has room for 8,192 runners.

The host side, `::<2i>`, is the /127's first address, which is also its subnet-router anycast address. RFC 6164 lets a point-to-point link use it as long as nothing on the link claims the anycast address.

## On a runner

- **Opt-in per host:** `"ipv6": true` in `runner.json`, off by default, set through Ansible (see [Ansible](#ansible)). With it off, cells get no IPv6 address, as today. With it on, the runner refuses to start unless `net.inet6.ip6.forwarding` is `1`.
- **The host's egress address is named, and must be stable.** NAT uses one address the admin names (`ext_ip6`, or `acr_ipv6_address` in Ansible), never a SLAAC temporary or deprecated one, which would change and defeat allowlists.
- **Platform link:** the runner adds the host-side address when it brings up the epair:

  ```
  ifconfig aj<i>a inet6 fd00:b1e5:5ed:<n>::<2i>/127 -ifdisabled no_dad
  ```

  Both addresses on a /127 are the platform's own, so duplicate address detection is off on both sides. That saves the second or so it takes before an address can be used.
- **In the jail,** `start.sh` adds:

  ```
  ifconfig aj<i>b inet6 fd00:b1e5:5ed:<n>::<2i+1>/127 -ifdisabled -accept_rtadv no_dad
  route -6 -q add default fd00:b1e5:5ed:<n>::<2i>
  ip6addrctl add ::1/128 50 0          # and the rest of FreeBSD's default table (RFC 6724)
  ```

  Addresses are static: the host never sends router advertisements on cell links, and the jail ignores them.
- **Address selection.** A new VNET jail starts with an empty `ip6addrctl` table, and jails never run `/etc/rc`, so the jail installs FreeBSD's default table itself, the same one `/etc/rc.d/ip6addrctl` gives the host. Because a cell's source address is a ULA, programs that use the C library then prefer IPv4 for names with both A and AAAA records, and use IPv6 for IPv6-only destinations. Without the table they'd try IPv6 first. Go programs sort addresses themselves, by the same rules.
- **The kernel's own `fe80::` address** on each side of the link can stay tentative for a moment after the link comes up. Nothing uses it: neighbor discovery works over the platform addresses straight away.
- **Builds** use the same platform link code, so build jails get IPv6 too and can download packages from IPv6-only mirrors.
- **DNS doesn't change.** Cells keep using `100.96.0.53`, which already answers AAAA queries.
- **Changing the setting** affects cells as they start. Running cells keep what they have until their next restart or rollout.

## pf

`pf.conf` gains a prefix variable, the IPv6 private ranges, a NAT rule, and a rule for neighbor discovery:

```
cells6 = "fd00:b1e5:5ed::/48"
table <private> const { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.0.0/16, 100.64.0.0/10, \
                        fc00::/7, fe80::/10, ff00::/8 }

nat on $ext_if inet  from $cells  to any -> ($ext_if)
nat on $ext_if inet6 from $cells6 to any -> $ext_ip6     # the host's stable global IPv6 address

pass all
block log on angel
pass  quick on angel inet6 proto icmp6 icmp6-type { neighbrsol, neighbradv } no state
block in quick log on angel from urpf-failed
pass  in quick on angel proto { udp tcp } to $resolver port 53
block in quick log on angel to ($ext_if)
block in quick log on angel to <private>
anchor "angel/*"
```

- **Neighbor discovery must pass before the private block.** pf never sees ARP, so IPv4 needs no such rule. Neighbor discovery is ICMPv6 to link-local and multicast addresses, so without this rule the default deny on `angel` would cut every link. The rule has no direction, because the host solicits too.
- **`urpf-failed` works for IPv6 as is.** The host has a connected route for each /127 through the cell's own epair, so a spoofed source is dropped the same way.
- **`($ext_if)` covers both families,** so a cell can't reach the host's own IPv6 address either.
- **NAT66 names its address.** pf expands `($ext_if)` to every address on the interface, link-local and deprecated ones included (`pfi_instance_add` in `sys/netpfil/pf/pf_if.c`), and a NAT rule rotates through them round-robin, so some connections would leave from an address that can't work. `($ext_if:0)` skips only link-local addresses and takes the first of the rest, which can be a deprecated one. So the rule names the stable address, the way a host's own IPv6 NAT usually does. IPv4 keeps `($ext_if)`, which follows a DHCP address.
- **Without IPv6,** the NAT66 rule matches nothing, so `ext_ip6` can stay a placeholder.

**Per-cell anchors** (`anchorRules`) get an IPv6 rule next to the IPv4 one, **on the same dummynet pipes**:

```
pass in quick on aj<i>a inet  to any keep state dnpipe (<up>, <down>)
pass in quick on aj<i>a inet6 to any keep state dnpipe (<up>, <down>)
```

Both families share one cap, so a tier's limit holds however a cell's traffic is split. Without the second rule, IPv6 is simply blocked; it never gets past the caps. ICMPv6 errors, including "packet too big" for path MTU discovery, are matched to their connection's state and pass with it. The edge rule stays IPv4 only.

## Ansible

The runner playbook (`runner/deploy/angelcloud-runner.service/ansible.yaml`) turns IPv6 on per host, from `host.yaml` next to the deployed playbook. A deploy replaces `ansible.yaml` but never `host.yaml`:

```yaml
acr_ipv6: true
acr_ipv6_address: 2401:db8::1    # the host's stable global IPv6 address, as ifconfig prints it
```

**Whatever `acr_ipv6` is set to,** the cells block gets the neighbor discovery pass, and `fc00::/7, fe80::/10, ff00::/8` in the private list.

**With `acr_ipv6: true`,** the playbook also, before it writes any pf rule:

1. Fails unless `acr_ipv6_address` is set, and is on the host and usable: not deprecated, tentative, duplicated, detached or temporary.
2. Sets `ipv6_gateway_enable=YES` and turns on `net.inet6.ip6.forwarding` now, next to the existing `gateway_enable=YES`.
3. Maintains `ext_ip6 = "<acr_ipv6_address>"` in the PF configuration and adds `nat on $ext_if inet6 from fd00:b1e5:5ed::/48 to any -> $ext_ip6` to the NAT block. The macro is inserted at the start of the file if missing, so it is defined before any rules reference it. Both changes are syntax-validated before installation.
4. Writes `"ipv6": true` to `runner.json`, which restarts the runner. Running cells aren't touched; they get IPv6 at their next start.

Setting it back to `false` writes `"ipv6": false`. Forwarding stays on, because something else on the host may depend on it.

The pf changes follow the playbook's existing rule: they're checked with `pfctl -n` but not loaded, and the admin reloads pf at a moment that suits. Until then, cells that start with IPv6 have an address but no IPv6 route out. A host set up by hand from `etc/pf.conf` gets the same lines in that file.

## Metrics

The Prometheus metrics work the same, with no changes to the exporter.

- `angelcloud_cell_network_receive_bytes_total` and `angelcloud_cell_network_transmit_bytes_total` (`iface="platform"`) read the byte counters of the cell's epair from the kernel's interface list (`NET_RT_IFLIST`). The kernel counts every frame on the interface, whatever its address family. A cell's IPv6 traffic shares the IPv4 platform link, so it's included automatically.
- There's no split by family. A per-family series would need pf counters, which nothing needs yet.
- The counts include a little neighbor discovery traffic between the host and the jail, just as IPv4 counts include ARP.
- Billing and charts built on these series need no change.

## Verified on the development VM

The development VM has no IPv6 route to the internet, so the tests used a stand-in upstream at `2001:db8::1`: a VNET jail on its own epair, the host's IPv6 default route through it, and the same NAT66 and `($ext_if)` rules written for that interface. The host tests are `TestIPv6OnHost` and `TestNetCapsOnHost` in the runner (`NETTEST_IPV6=1`, and `NETTEST_UPSTREAM6` for the stand-in).

- **Egress is NATed to the host's global address:** the far end saw `2001:db8::10`. That test still used `($ext_if)`, and passed only because the stand-in's interface had a single usable address; a production host with a deprecated address showed why the rule now names its address.
- **The jail and host addresses are usable at once** (`no_dad`), and the host side doesn't claim the /127's subnet-router anycast address.
- **The address selection table is installed** in the jail. Without it, a new VNET jail has none.
- **Isolation holds:** the jail can't reach the host's public IPv6 address, the host side of its link, or another cell's address, and a spoofed source from inside the jail is dropped. Neighbor discovery works with pf on.
- **One cap covers both families:** with a 50 Mbit/s down cap, an IPv6 download got 47.6 Mbit/s alone, and IPv4 and IPv6 together got 3.5 + 42.7 = 46.2. With IPv6 off, the IPv4 caps are unchanged (19.2 of 20 up, 48.4 of 50 down).
- **IPv6 traffic is counted:** the cell's receive counter, which the Prometheus metrics read, went up by the bytes of an IPv6 download.

## Verified on a host

On a FreeBSD host with a deprecated address on `ext_if` next to the stable one that `acr_ipv6_address` names, `TestIPv6OnHost` passed against the real internet: a cell's IPv6 traffic left from the stable address, and isolation and anti-spoofing held. The cell's receive counter counted an IPv6 download. Reloading pf there kept podman's `<cni-nat>` entries: a `persist` table defined without addresses isn't emptied by a reload.
