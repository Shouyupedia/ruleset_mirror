# ruleset mirror

## Binary rule sets

GitHub Actions compiles supported sources alongside the original files:

- `Clash/domainset/*.txt` becomes domain-behavior `*.mrs`.
- CIDR-only `Clash/ip/*.txt` becomes ipcidr-behavior `*.mrs`.
- `sing-box/{domainset,non_ip,ip}/*.json` becomes `*.srs`.

Mihomo MRS does not support classical rule sets. `Clash/non_ip` and IP files
containing unsupported rules such as `IP-ASN` remain available in source form
and are not converted into incomplete binaries.

Human pushes to matching source paths trigger the compiler directly. Scheduled
upstream synchronization calls the same reusable compiler explicitly after its
source commit is pushed, because pushes made with `GITHUB_TOKEN` do not create
another push-triggered workflow run.

<!-- BEGIN_GUARD_REPORT -->
## Auto Update Guard Report

- Updated from: `29160176f04d67a5b5c97d1a6f4ce82c1884e3d0`
- Upstream head: `f343af2b7e7a37b541424c0d740069c7a8c29306`
- Time (UTC): 2026-12-02 02:38:55Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 36
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 3

### Skipped file list
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1647, changed=4031, add=928, del=3103, base_lines=3461, new_lines=1286)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1644, changed=4031, add=928, del=3103, base_lines=3462, new_lines=1287)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1650, changed=4025, add=925, del=3100, base_lines=3455, new_lines=1280)

<!-- END_GUARD_REPORT -->
