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

- Updated from: `30cbd9452e70fea39ccd2c2b56fa79f17795dad1`
- Upstream head: `09bd76d8f5f5f670bb8ad403690f068cf9283d07`
- Time (UTC): 2026-12-05 20:32:15Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 20
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 6

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7350, changed=264140, add=263931, del=209, base_lines=95628, new_lines=359350)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1699, changed=4049, add=946, del=3103, base_lines=3461, new_lines=1304)
- `List/domainset/reject_extra.conf` (ratio=0.7350, changed=264140, add=263931, del=209, base_lines=95628, new_lines=359350)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1696, changed=4049, add=946, del=3103, base_lines=3462, new_lines=1305)
- `sing-box/domainset/reject_extra.json` (ratio=0.7347, changed=264133, add=263927, del=206, base_lines=95802, new_lines=359523)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1702, changed=4043, add=943, del=3100, base_lines=3455, new_lines=1298)

<!-- END_GUARD_REPORT -->
