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

- Updated from: `df904b3700d1c94447240a3043cc30d251fecc56`
- Upstream head: `f581e57e771fa86ae13de532d1b4b7f91da9dfe0`
- Time (UTC): 2026-12-14 14:12:02Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 27
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 7

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7464, changed=270609, add=268774, del=1835, base_lines=95628, new_lines=362567)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1716, changed=4055, add=951, del=3104, base_lines=3461, new_lines=1308)
- `List/domainset/reject_extra.conf` (ratio=0.7464, changed=270609, add=268774, del=1835, base_lines=95628, new_lines=362567)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1713, changed=4055, add=951, del=3104, base_lines=3462, new_lines=1309)
- `Mock/www-googlesyndication-com_adsbygoogle.js` (ratio=0.9798, changed=291, add=249, del=42, base_lines=90, new_lines=297)
- `sing-box/domainset/reject_extra.json` (ratio=0.7460, changed=270609, add=268777, del=1832, base_lines=95802, new_lines=362747)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1719, changed=4049, add=948, del=3101, base_lines=3455, new_lines=1302)

<!-- END_GUARD_REPORT -->
