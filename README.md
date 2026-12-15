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

- Updated from: `13417fcc7709c4b8b36132b8de8b97fccc5d92a6`
- Upstream head: `f6a171a0a638393d01336e0b2cdf4d26c1868b50`
- Time (UTC): 2026-12-15 13:58:21Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 15
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 7

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7481, changed=272031, add=270010, del=2021, base_lines=95628, new_lines=363617)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.2557, changed=4346, add=1242, del=3104, base_lines=3461, new_lines=1599)
- `List/domainset/reject_extra.conf` (ratio=0.7481, changed=272031, add=270010, del=2021, base_lines=95628, new_lines=363617)
- `List/ip/china_ip_ipv6.conf` (ratio=1.2553, changed=4346, add=1242, del=3104, base_lines=3462, new_lines=1600)
- `Mock/www-googlesyndication-com_adsbygoogle.js` (ratio=0.9798, changed=291, add=249, del=42, base_lines=90, new_lines=297)
- `sing-box/domainset/reject_extra.json` (ratio=0.7478, changed=272031, add=270013, del=2018, base_lines=95802, new_lines=363797)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.2562, changed=4340, add=1239, del=3101, base_lines=3455, new_lines=1593)

<!-- END_GUARD_REPORT -->
