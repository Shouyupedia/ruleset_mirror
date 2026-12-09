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

- Updated from: `a667c4d6ce920715ba0d999e1d525b7ad1118a30`
- Upstream head: `46e76dcff9d694b183f717d6f169a2315b8aa3e6`
- Time (UTC): 2026-12-09 11:28:43Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 15
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 6

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7401, changed=268240, add=267513, del=727, base_lines=95628, new_lines=362414)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1705, changed=4051, add=947, del=3104, base_lines=3461, new_lines=1304)
- `List/domainset/reject_extra.conf` (ratio=0.7401, changed=268240, add=267513, del=727, base_lines=95628, new_lines=362414)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1701, changed=4051, add=947, del=3104, base_lines=3462, new_lines=1305)
- `sing-box/domainset/reject_extra.json` (ratio=0.7398, changed=268240, add=267516, del=724, base_lines=95802, new_lines=362594)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1708, changed=4045, add=944, del=3101, base_lines=3455, new_lines=1298)

<!-- END_GUARD_REPORT -->
