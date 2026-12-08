# sb-site — sing-box + decoy-site VLESS node (custom build)

Custom build of [KJGX66F/singbox-cf-node](https://github.com/KJGX66F/singbox-cf-node): a single
Docker container where Caddy serves a normal-looking website on every path except the secret
WebSocket path, which it reverse-proxies to sing-box (VLESS + WS).

Differences from upstream:

- No Cloudflare in front. The node is reached directly at the platform-assigned domain
  (Cloady endpoint, TLS on 443). Do not add an orange-cloud proxy unless latency is
  really bad.
- The decoy site is `site/index.html`. Change that file to change what visitors see.

## Environment variables

| Variable | Required | Default | Notes |
|---|---|---|---|
| `UUID` | yes | none | Node UUID, generate one per node |
| `WS_PATH` | no | `/ray` | Secret path, change to something unguessable |
| `PORT` | no | `3000` | Container web port |

## Image

GitHub Actions builds the image on every push to `main` and publishes it to
`ghcr.io/p51py/sb-site:latest`. The package is public so deployment platforms can
pull it without credentials.

## Deploy (Cloady)

Upload a one-line Dockerfile with `FROM ghcr.io/p51py/sb-site:latest` and deploy
it with port 3000, scale 0.5 CPU / 0.5 GB, price 0, and the three variables above.
The link page is at `https://<host>/<UUID>/` (note the trailing slash).
