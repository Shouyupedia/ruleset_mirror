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

- Updated from: `3e39da4a0cf19d0244def092dfb0e751468bd917`
- Upstream head: `f295a78c80aaa629bd5042b305e1a0439dbcddad`
- Time (UTC): 2026-12-08 18:32:19Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 30
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 6

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7392, changed=267013, add=266291, del=722, base_lines=95628, new_lines=361197)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1705, changed=4051, add=947, del=3104, base_lines=3461, new_lines=1304)
- `List/domainset/reject_extra.conf` (ratio=0.7392, changed=267013, add=266291, del=722, base_lines=95628, new_lines=361197)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1701, changed=4051, add=947, del=3104, base_lines=3462, new_lines=1305)
- `sing-box/domainset/reject_extra.json` (ratio=0.7389, changed=267013, add=266294, del=719, base_lines=95802, new_lines=361377)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1708, changed=4045, add=944, del=3101, base_lines=3455, new_lines=1298)

<!-- END_GUARD_REPORT -->
