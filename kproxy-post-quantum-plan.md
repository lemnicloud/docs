# kproxy post-quantum TLS plan

Status: implemented 2026-12-03. See [Results](#results).

This plan enables hybrid post-quantum key exchange (`X25519MLKEM768`) on every
kproxy TLS listener, with classical fallback for clients that don't support it. See
[kproxy.md](kproxy.md) for the proxy itself.

Only key exchange changes. Certificates, signatures and cipher suites stay as they
are. Post-quantum key exchange protects recorded traffic from later decryption
("harvest now, decrypt later"). Post-quantum certificates are not yet supported by
browsers or public CAs and are out of scope.

## Current state

kproxy has two TLS stacks:

- **TCP (HTTP/1.1 and HTTP/2):** Pingora 0.9.1 with the `openssl` crate, linked
  dynamically against FreeBSD 15.1 base OpenSSL 3.5 (`OPENSSL_NO_VENDOR=1`).
  `TlsSettings::with_callbacks` resolves certificates per SNI and records TLS
  metadata for access logs. `mozilla_intermediate_v5` does not set groups on
  OpenSSL 3, so OpenSSL's defaults apply. OpenSSL 3.5's defaults already include
  `X25519MLKEM768`, but a system `openssl.cnf` can override them, and the
  negotiated group is not logged.
- **UDP (HTTP/3):** Quinn 0.11 with rustls 0.23 on the `ring` provider, which has
  no ML-KEM. Outbound clients (`reqwest` for CrowdSec and Anubis, `tonic` for the
  control connection) also use rustls on `ring`.

Moving Pingora to rustls is not an option: in Pingora 0.9.1,
`TlsAccept::certificate_callback` is OpenSSL/BoringSSL-only, and the rustls backend
is experimental with incomplete handshake metadata.

## Approach

Keep TCP on Pingora and base OpenSSL, and make the group list explicit. Move every
rustls user from `ring` to `aws-lc-rs`, which implements ML-KEM.

### Group selection

The two stacks choose groups differently:

- **OpenSSL 3.5** prefers groups in the server's order. kproxy sets
  `X25519MLKEM768:SecP256r1MLKEM768 / X25519:secp256r1:secp384r1`. The `/`
  separates priority tiers: a client that supports a hybrid group but only sent a
  classical key share is asked to retry (HelloRetryRequest) with the hybrid one.
  The tier syntax only parses on OpenSSL 3.5 or newer, so startup fails on an older
  library or one built without ML-KEM. Setting the list in code overrides
  `openssl.cnf`.
- **rustls** follows the client's preference order. A client that lists
  `X25519MLKEM768` first gets it; a classical-only client gets `X25519` with no
  extra round trip. The `prefer-post-quantum` feature only reorders the provider's
  list, which affects kproxy's outbound connections (it is a client there), not
  HTTP/3 server selection. Current browsers and OpenSSL 3.5 clients list the
  hybrid group first.

### Process-wide rustls provider

`reqwest` without `ring` asks rustls for a process-wide default provider and
panics if none is installed. kproxy installs the `aws-lc-rs` provider before
building any rustls client. HTTP/3 and the h3 test client pass the provider
explicitly. `tonic` uses the installed default.

## Changes

### `kproxy/Cargo.toml`, `Cargo.lock`

- `rustls`: `default-features = false`, features `aws_lc_rs`, `std`,
  `prefer-post-quantum`.
- `quinn`: `rustls-aws-lc-rs` instead of `rustls-ring`. With both enabled, Quinn
  uses `ring` for its own defaults.
- `tonic`: `tls-aws-lc` instead of `tls-ring`; keep `tls-native-roots`.
- `reqwest`: `rustls-tls-webpki-roots-no-provider` instead of `rustls-tls` (which
  forces `ring`). CrowdSec endpoints may use `https://`, so reqwest keeps TLS.
- `openssl-sys`: direct dependency on the version `openssl` already uses, for
  `SSL_get0_group_name`.
- `ring` must not appear in `cargo tree -i ring`.

### `kproxy/src/tls.rs` (new)

- `install_provider()`: installs `aws_lc_rs::default_provider()` once; idempotent.
- `GROUPS`: the OpenSSL group list above.
- `negotiated_group(&SslRef)`: name of the negotiated group via
  `SSL_get0_group_name` (OpenSSL 3.2+). `SSL_get_negotiated_group` returns a NID,
  which provider-backed hybrid groups don't have.

### `kproxy/src/main.rs`

- Call `install_provider()` first.
- After `TlsSettings::with_callbacks`, call `set_groups_list(GROUPS)` and fail
  startup on error. Log the OpenSSL version at startup.

### `kproxy/src/quic.rs`, `src/state.rs`, `src/crowdsec.rs`, `src/anubis.rs`

- HTTP/3 server and the QUIC certificate signer use `aws_lc_rs`.
- `handshake_complete_callback` adds `key_exchange_group` to the TLS metadata, so
  HTTP/1.1 and HTTP/2 access logs show it.
- Client constructors call `install_provider()`, so unit tests that build clients
  don't depend on `main`.

HTTP/3 access logs can't include the group: Quinn exposes it only behind an
internal test feature. HTTP/3 negotiation is verified by the test client instead.

### `kproxy/examples/h3-get.rs`

- Use `aws_lc_rs`. Add `--kx <group>` to offer only one group (`X25519MLKEM768`,
  `X25519` or `secp256r1`). A successful request with only the hybrid group proves HTTP/3
  negotiated it, and one with only `X25519` proves the fallback.

### Backend integration test (`backend/internal/platform/kproxy_test.go`)

- HTTP/2: assert Go's client (which prefers `X25519MLKEM768`) negotiated it, and
  that clients restricted to `X25519`, P-256, or TLS 1.2 with P-256 still connect.
- HTTP/3: run `h3-get` with each `--kx` group.
- Access log: the HTTP/2 record has `tls.key_exchange_group` set to `X25519MLKEM768`.

### Build

`aws-lc-sys` compiles AWS-LC from C through the existing `CC_<target>` wrappers in
`scripts/build-freebsd.sh`, the same path `ring` used. It is linked statically, so
production needs no new packages. If pregenerated bindings are missing for a
target, it needs bindgen with libclang, which Homebrew `llvm` provides. Build both
`x86_64-unknown-freebsd` and `aarch64-unknown-freebsd` before deploying.

## Verification

1. `cargo test --locked --all-targets`; `cargo tree -i ring` is empty.
2. `make build-freebsd` for both FreeBSD targets; the binary still links base
   `libssl`/`libcrypto`.
3. Backend `TestKproxy*` with `KPROXY_TEST_BINARY` and `KPROXY_H3_TEST_BINARY`.
4. On a deployed edge:
   - `openssl s_client -connect <edge>:443 -servername <host> -tls1_3 -groups X25519MLKEM768`
     negotiates `X25519MLKEM768`.
   - `-groups X25519`, `-groups P-256` and `-tls1_2` still connect.
   - Access-log `tls.key_exchange_group` shows the group for HTTP/1.1 and HTTP/2.
   - A browser over HTTP/3 loads the site (Chrome: `chrome://net-internals` or
     DevTools Security shows `X25519MLKEM768`).

## Results

- `cargo test --all-targets`, clippy and the deploy script tests pass.
  `cargo tree -i ring` is empty for the FreeBSD and macOS targets (only a wasm-only
  Quinn dependency keeps it).
- `x86_64-unknown-freebsd` cross-builds with no build script changes. The binary
  links `libssl.so.35`/`libcrypto.so.35` dynamically and imports
  `SSL_get0_group_name@OPENSSL_3_5_0`; AWS-LC is static with prefixed symbols.
- `aarch64-unknown-freebsd` is a tier 3 Rust target with no prebuilt standard
  library, so it was not built. This predates the change.
- Backend `TestKproxy*` pass with the new assertions, including the HTTP/3 ACME
  challenge now returning `test-acme-token.thumbprint`. `TestKproxyEndToEnd` runs
  when `KPROXY_TEST_BINARY` is set, and its HTTP/3 checks when
  `KPROXY_H3_TEST_BINARY` is set.
- OpenSSL group-list checks with `s_server`/`s_client`:
  - With the tiered list, a client that supports `X25519MLKEM768` but sent only an
    `X25519` share is retried into `X25519MLKEM768`. With a flat list it stays on
    `X25519`.
  - TLS 1.2 with only `X25519` offered fails against an ECDSA P-256 certificate.
    It does with OpenSSL's defaults too: for TLS 1.2, ECDSA needs the
    certificate's curve among the client's groups.
- Behavior change: P-521 certificates now load for HTTP/3 (`ring` couldn't sign
  with them). The skipped-certificate unit test uses Ed448 instead.

## Rollout

Rebuild and deploy kproxy, then restart the edge service. No backend, runner or
configuration change is needed. Rolling back is redeploying the previous binary.
