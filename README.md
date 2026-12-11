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

- Updated from: `fe5827400886b71470f7772c1f50d0deb98f1726`
- Upstream head: `af6344745da3335f06c1a6c6bd610bc0a7bfb28c`
- Time (UTC): 2026-12-11 15:10:58Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 15
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 7

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7431, changed=270538, add=269496, del=1042, base_lines=95628, new_lines=364082)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1719, changed=4056, add=952, del=3104, base_lines=3461, new_lines=1309)
- `List/domainset/reject_extra.conf` (ratio=0.7431, changed=270538, add=269496, del=1042, base_lines=95628, new_lines=364082)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1716, changed=4056, add=952, del=3104, base_lines=3462, new_lines=1310)
- `Mock/www-googlesyndication-com_adsbygoogle.js` (ratio=0.9798, changed=291, add=249, del=42, base_lines=90, new_lines=297)
- `sing-box/domainset/reject_extra.json` (ratio=0.7427, changed=270538, add=269499, del=1039, base_lines=95802, new_lines=364262)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1722, changed=4050, add=949, del=3101, base_lines=3455, new_lines=1303)

<!-- END_GUARD_REPORT -->
