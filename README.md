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

- Updated from: `4bbb7ffee5c01b88a7e60abb4784a491bcb72fd8`
- Upstream head: `d5adca31ab52d0a607fcee669b0d726a7bb0d116`
- Time (UTC): 2026-12-03 07:28:04Z
- Threshold: 0.5
- Min changed lines: 10
- Force update: false
- Updated files: 36
- Added files: 0
- Upstream deleted but kept: 0
- Skipped files (ratio>0.5 AND changed>=10): 3

### Skipped file list
- `Clash/ip/china_ip_ipv6.txt` (ratio=1.1696, changed=4048, add=945, del=3103, base_lines=3461, new_lines=1303)
- `List/ip/china_ip_ipv6.conf` (ratio=1.1693, changed=4048, add=945, del=3103, base_lines=3462, new_lines=1304)
- `sing-box/ip/china_ip_ipv6.json` (ratio=1.1699, changed=4042, add=942, del=3100, base_lines=3455, new_lines=1297)

<!-- END_GUARD_REPORT -->
