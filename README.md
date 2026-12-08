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

- Updated from: `d600e404627bbda4ca845e22ee61d78aaf5e4d7d`
- Upstream head: `e4aac9e7fae1c914d7c08d5da79801271f730777`
- Time (UTC): 2026-12-08 02:03:19Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 17
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 6

### Skipped file list
- `Clash/domainset/reject_extra.txt` (ratio=0.7361, changed=264018, add=263525, del=493, base_lines=95628, new_lines=358660)
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1702, changed=4050, add=947, del=3103, base_lines=3461, new_lines=1305)
- `List/domainset/reject_extra.conf` (ratio=0.7361, changed=264018, add=263525, del=493, base_lines=95628, new_lines=358660)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1698, changed=4050, add=947, del=3103, base_lines=3462, new_lines=1306)
- `sing-box/domainset/reject_extra.json` (ratio=0.7357, changed=264011, add=263521, del=490, base_lines=95802, new_lines=358833)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1705, changed=4044, add=944, del=3100, base_lines=3455, new_lines=1299)

<!-- END_GUARD_REPORT -->
