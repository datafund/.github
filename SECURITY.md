# Security policy

This policy applies to every Datafund repository that does not have its own security policy.

## Report a vulnerability privately

Please do not open a public issue, discussion or pull request about a security problem. Anyone can read those. A public report puts users at risk before a fix exists.

Report it privately instead, in one of these ways:

- **Email info@datafund.io.** This always works, for every Datafund repository.
- **Use GitHub's private report.** Some repositories show a **Report a vulnerability** button on their **Security** tab. Where you see it, you can use it. Only you and the maintainers can read the report. GitHub explains how in [Privately reporting a security vulnerability](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability).

## What to include

- The affected repository, and the package version or website address.
- The steps to reproduce the problem.
- The impact: what an attacker could do, and to whom.

If you found a leaked key or password, tell us where it is (the file, commit or address). Please do not copy the secret itself into your report.

## What this policy covers

This policy covers the Swarm provenance toolkit:

| Part | Where to find it | Source code |
|---|---|---|
| Software development kit (SDK) for JavaScript and TypeScript | npm package `@datafund/swarm-provenance` | [swarm_provenance_SDK](https://github.com/datafund/swarm_provenance_SDK) |
| Command-line tool | PyPI package `swarm-provenance-cli` | [swarm_provenance_CLI](https://github.com/datafund/swarm_provenance_CLI) |
| Model Context Protocol (MCP) server | PyPI package `swarm-provenance-mcp` | [swarm_provenance_MCP](https://github.com/datafund/swarm_provenance_MCP) |
| Provenance gateway | `provenance-gateway.datafund.io` (production) and `provenance-gateway.dev.datafund.io` (staging) | [swarm_connect](https://github.com/datafund/swarm_connect) |
| Smart contracts | Base Sepolia test network only | [ConsentsBasedDataProvenance](https://github.com/datafund/ConsentsBasedDataProvenance) |
| Data provenance web app | `dataprovenance.app` | not public |
| Documentation | GitHub | [provenance](https://github.com/datafund/provenance) |

Some parts handle real money, and some do not:

- The production gateway takes payments in real USDC on the Base mainnet network. USDC is a digital coin worth one US dollar. A flaw there can cost people real money.
- The staging gateway takes Base Sepolia test USDC, which has no real value.
- The smart contracts are deployed on the Base Sepolia test network only. They hold nothing of real value.

## Supported versions

We fix security problems in the latest release of each package. For the gateway and the web app, we fix the version running at the addresses above.

## Other Datafund repositories

For a Datafund repository not listed above, please still report privately, by email to info@datafund.io. These repositories have no named supported versions.

## What to expect

- We will confirm that we received your report.
- We will then fix the problem, or tell you what we decided and why.
- There is no bug bounty. We do not pay for reports.
