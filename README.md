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

- Updated from: `3f9c1026e9498279ed84b49337d15f3de82fcbad`
- Upstream head: `62fe8259414127f8f49a283680d0f5f9b5bd5669`
- Time (UTC): 2026-12-16 08:36:38Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 15
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 7

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7486, changed=272554, add=270504, del=2050, base_lines=95628, new_lines=364082)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1716, changed=4055, add=951, del=3104, base_lines=3461, new_lines=1308)
- `List/domainset/reject_extra.conf` (ratio=0.7486, changed=272554, add=270504, del=2050, base_lines=95628, new_lines=364082)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1713, changed=4055, add=951, del=3104, base_lines=3462, new_lines=1309)
- `Mock/www-googlesyndication-com_adsbygoogle.js` (ratio=0.9798, changed=291, add=249, del=42, base_lines=90, new_lines=297)
- `sing-box/domainset/reject_extra.json` (ratio=0.7482, changed=272554, add=270507, del=2047, base_lines=95802, new_lines=364262)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1719, changed=4049, add=948, del=3101, base_lines=3455, new_lines=1302)

<!-- END_GUARD_REPORT -->
