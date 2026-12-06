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

- Updated from: `7ff6c0797e2ca6e32f7fb8a75f65c8a866a0139d`
- Upstream head: `bf3cf63a276df63838fcd9dee0525212f726fa98`
- Time (UTC): 2026-12-06 20:34:19Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 9
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 6

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7356, changed=264289, add=263976, del=313, base_lines=95628, new_lines=359291)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1699, changed=4049, add=946, del=3103, base_lines=3461, new_lines=1304)
- `List/domainset/reject_extra.conf` (ratio=0.7356, changed=264289, add=263976, del=313, base_lines=95628, new_lines=359291)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1696, changed=4049, add=946, del=3103, base_lines=3462, new_lines=1305)
- `sing-box/domainset/reject_extra.json` (ratio=0.7352, changed=264282, add=263972, del=310, base_lines=95802, new_lines=359464)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1702, changed=4043, add=943, del=3100, base_lines=3455, new_lines=1298)

<!-- END_GUARD_REPORT -->
