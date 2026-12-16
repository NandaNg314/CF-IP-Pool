# Cloudflare EdgeTunnel 自维护 IP 池（Linux 探针 + 自动发布）

Self-hosted low-traffic Cloudflare edge IP pool scanner for EdgeTunnel.
Runs every 6 hours on a Guangdong (Guangzhou) vantage point, probes Cloudflare
`AS13335` IPv4 ranges with a two-stage TCP/TLS check, groups results by real
Cloudflare colo (`CF-Ray` suffix), and publishes the list to:

- EdgeTunnel KV `ADD.txt` (directly consumed by the subscription)
- This repository: [`ips.txt`](./ips.txt) (same `IP:443#remark` format)

## How it works

1. Fetch official IPv4 CIDRs from `https://api.cloudflare.com/client/v4/ips`
2. Randomly sample `/20` blocks (prefix diversity) plus re-check previous winners
3. Also probe user-supplied non-official candidates from `/etc/edt-ip-pool/extra.txt`
   (`IP`, `IP:port`, or `CIDR`; all are re-validated, none trusted blindly)
4. Stage 1: TCP connect only (no payload, ~0.2 KB/IP)
5. Stage 2: one tiny TLS `GET /admin` per finalist; validates HTTP 302 `/login`
   and extracts the real colo from `CF-Ray`
6. Keep top N nodes per country (capped at 30 total) and publish

Typical traffic: ~15 MB per run (~60 MB/day at 6-hour cadence), well under the
100 MB/run budget.

## Credits

Maintained by [NandaNg314](https://github.com/NandaNg314).
