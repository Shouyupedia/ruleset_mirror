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

- Updated from: `9a9d02527b4e4026daa6f140c88ba193d64173fd`
- Upstream head: `55fb40cff2e5681bb729f4a6de4ad6ea5bb95cfe`
- Time (UTC): 2026-12-05 07:51:36Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 23
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 6

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7351, changed=264156, add=263939, del=217, base_lines=95628, new_lines=359350)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1708, changed=4052, add=946, del=3106, base_lines=3461, new_lines=1301)
- `List/domainset/reject_extra.conf` (ratio=0.7351, changed=264156, add=263939, del=217, base_lines=95628, new_lines=359350)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1704, changed=4052, add=946, del=3106, base_lines=3462, new_lines=1302)
- `sing-box/domainset/reject_extra.json` (ratio=0.7347, changed=264149, add=263935, del=214, base_lines=95802, new_lines=359523)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1711, changed=4046, add=943, del=3103, base_lines=3455, new_lines=1295)

<!-- END_GUARD_REPORT -->
