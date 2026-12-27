# Security policy

## Supported versions

Security fixes are applied to the latest released version, `0.2.3`, only; please
upgrade to the newest release before reporting an issue.

| Version | Supported |
|---------|-----------|
| 0.2.3 (latest) | ✅ |

## Reporting a vulnerability

Please report suspected vulnerabilities privately via
[GitHub Security Advisories](https://github.com/wickra-lib/wickra-impact/security/advisories/new),
not in public issues. We acknowledge a report within 5 working days and coordinate a
fix and disclosure timeline with you.

## Scope

In scope: a strategy spec, candle series or recorded order book that makes the
library panic, and a report that differs between two languages for the same
request. Impact reads recorded data and simulates fills against it; it sends no
order, needs no key and compiles nothing. See [THREAT_MODEL.md](THREAT_MODEL.md).

## Is this file ours?

Ask GitHub, for any crate, wheel, sdist, NuGet package, jar or C ABI archive of a
release:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-impact
```

[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain)
shows a good answer and covers what the command does not: the npm packages, the
signed tag and the dependencies.
