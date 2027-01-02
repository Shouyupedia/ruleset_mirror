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

- Updated from: `2ee49c17277d55342435b7828ae5af504713b1c4`
- Upstream head: `9026da8ea8c47f57828c4f60673ee351e36a4403`
- Time (UTC): 2027-01-02 18:26:22Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 9
- Added files: 0
- Upstream deleted but kept: 1
- Skipped files (ratio>0.5 AND changed>=10): 31

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7611, changed=277676, add=273450, del=4226, base_lines=95628, new_lines=364852)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.2514, changed=4331, add=1224, del=3107, base_lines=3461, new_lines=1578)
- `Clash/ip/telegram_asn.txt` (ratio=0.6500, changed=13, add=6, del=7, base_lines=20, new_lines=19)
- `Clash/non_ip/cdn.txt` (ratio=1.2828, changed=127, add=63, del=64, base_lines=99, new_lines=98)
- `Clash/non_ip/domestic_cdn.txt` (ratio=0.7862, changed=125, add=112, del=13, base_lines=60, new_lines=159)
- `Clash/non_ip/download.txt` (ratio=0.6522, changed=15, add=7, del=8, base_lines=23, new_lines=22)
- `Clash/non_ip/reject.txt` (ratio=0.6594, changed=273, add=136, del=137, base_lines=414, new_lines=413)
- `Internal/domestic_cdn_download.txt` (ratio=0.5700, changed=228, add=222, del=6, base_lines=184, new_lines=400)
- `LegacyClashPremium/non_ip/cdn.txt` (ratio=0.8684, changed=33, add=16, del=17, base_lines=38, new_lines=37)
- `LegacyClashPremium/non_ip/domestic_cdn.txt` (ratio=0.7911, changed=125, add=112, del=13, base_lines=59, new_lines=158)
- `LegacyClashPremium/non_ip/reject.txt` (ratio=0.6341, changed=253, add=126, del=127, base_lines=399, new_lines=398)
- `List/domainset/reject_extra.conf` (ratio=0.7611, changed=277676, add=273450, del=4226, base_lines=95628, new_lines=364852)
- `List/ip/china_ip_ipv6.conf` (ratio=1.2513, changed=4332, add=1224, del=3108, base_lines=3462, new_lines=1578)
- `List/ip/telegram_asn.conf` (ratio=0.6500, changed=13, add=6, del=7, base_lines=20, new_lines=19)
- `List/non_ip/cdn.conf` (ratio=1.2828, changed=127, add=63, del=64, base_lines=99, new_lines=98)
- `List/non_ip/domestic_cdn.conf` (ratio=0.7862, changed=125, add=112, del=13, base_lines=60, new_lines=159)
- `List/non_ip/download.conf` (ratio=0.6250, changed=15, add=7, del=8, base_lines=24, new_lines=23)
- `List/non_ip/reject-url-regex.conf` (ratio=1.6283, changed=311, add=155, del=156, base_lines=191, new_lines=190)
- `List/non_ip/reject.conf` (ratio=0.6595, changed=275, add=137, del=138, base_lines=417, new_lines=416)
- `Mock/www-googlesyndication-com_adsbygoogle.js` (ratio=0.9798, changed=291, add=249, del=42, base_lines=90, new_lines=297)
- `Surfboard/non_ip/cdn.conf` (ratio=0.8684, changed=33, add=16, del=17, base_lines=38, new_lines=37)
- `Surfboard/non_ip/domestic_cdn.conf` (ratio=0.7911, changed=125, add=112, del=13, base_lines=59, new_lines=158)
- `Surfboard/non_ip/reject.conf` (ratio=0.6341, changed=253, add=126, del=127, base_lines=399, new_lines=398)
- `sing-box/domainset/reject_extra.json` (ratio=0.7614, changed=277822, add=273449, del=4373, base_lines=95802, new_lines=364878)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.2521, changed=4326, add=1223, del=3103, base_lines=3455, new_lines=1575)
- `sing-box/non_ip/cdn.json` (ratio=1.0270, changed=38, add=16, del=22, base_lines=37, new_lines=31)
- `sing-box/non_ip/domestic_cdn.json` (ratio=0.7677, changed=119, add=109, del=10, base_lines=56, new_lines=155)
- `sing-box/non_ip/my_git.json` (ratio=0.6875, changed=11, add=2, del=9, base_lines=16, new_lines=9)
- `sing-box/non_ip/my_us.json` (ratio=0.6667, changed=10, add=2, del=8, base_lines=15, new_lines=9)
- `sing-box/non_ip/reject.json` (ratio=0.6649, changed=250, add=124, del=126, base_lines=376, new_lines=374)
- `sing-box/non_ip/stream_eu.json` (ratio=0.6250, changed=10, add=2, del=8, base_lines=16, new_lines=10)

<!-- END_GUARD_REPORT -->
