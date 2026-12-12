# Security policy

## Reporting a vulnerability

Report vulnerabilities privately through GitHub's private vulnerability
reporting: open the repository's **Security** tab and choose **Report a
vulnerability**. Don't open a public issue, pull request, or discussion for a
security problem.

Include as much of the following as you can:

- The affected document, component, and version or commit.
- What an attacker can do, and what access they need first.
- Steps to reproduce, or a proof of concept.
- Any logs, requests, or configuration that help show the problem.

Please don't test against other people's namespaces or data, and keep the
details private until a fix is available.

We'll acknowledge the report and keep you updated while we work on a fix.
There is no bug bounty program.

## Scope

This policy covers this documentation repository: designs that describe an
insecure default, instructions that would expose credentials or tenant data,
and secrets committed by mistake.

For vulnerabilities in angelbase itself, report them in the repository of the
affected component: [backend](https://github.com/lemnicloud/backend),
[frontend](https://github.com/lemnicloud/frontend),
[runner](https://github.com/lemnicloud/runner),
[kproxy](https://github.com/lemnicloud/kproxy),
[kproxy-logs-ingest](https://github.com/lemnicloud/kproxy-logs-ingest), or
[runtimes](https://github.com/lemnicloud/runtimes).
