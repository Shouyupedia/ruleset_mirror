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

- Updated from: `f6b7d443dca79fef6cb17cd93968eb9bfdb4fc37`
- Upstream head: `3891c38ac3cfcbda915f4dd4553d409b8767c7a2`
- Time (UTC): 2026-12-12 09:37:53Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 20
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 7

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7433, changed=270855, add=269803, del=1052, base_lines=95628, new_lines=364379)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1719, changed=4056, add=951, del=3105, base_lines=3461, new_lines=1307)
- `List/domainset/reject_extra.conf` (ratio=0.7433, changed=270855, add=269803, del=1052, base_lines=95628, new_lines=364379)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1716, changed=4056, add=951, del=3105, base_lines=3462, new_lines=1308)
- `Mock/www-googlesyndication-com_adsbygoogle.js` (ratio=0.9798, changed=291, add=249, del=42, base_lines=90, new_lines=297)
- `sing-box/domainset/reject_extra.json` (ratio=0.7430, changed=270855, add=269806, del=1049, base_lines=95802, new_lines=364559)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1722, changed=4050, add=948, del=3102, base_lines=3455, new_lines=1301)

<!-- END_GUARD_REPORT -->
