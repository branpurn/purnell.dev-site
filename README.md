# purnell.dev

Public GitHub Pages source for the [purnell.dev](https://purnell.dev) homepage (Purnell Dev LLC).

This repo holds only the static homepage. Server and tunnel config stays in the private [branpurn/purnell.dev](https://github.com/branpurn/purnell.dev) repo and is not used for the live apex site.

## How it is served

- GitHub Pages, branch `main`, path `/`, custom domain `purnell.dev` (and `www.purnell.dev`).
- Cloudflare DNS for the zone `purnell.dev` points the apex at GitHub Pages (A/AAAA records) and `www` at `branpurn.github.io` (CNAME). Those nine records are **proxied** (orange cloud). The zone SSL/TLS mode is **Flexible** and was left unchanged.
- Visitors to `https://purnell.dev` receive Cloudflare's Universal SSL certificate (`CN=purnell.dev`, SAN `purnell.dev` and `*.purnell.dev`, issuer Google Trust Services WE1). Under Flexible, Cloudflare fetches the GitHub Pages origin over HTTP, so the GitHub `*.github.io` origin certificate is not used on the public edge.
- The records were first created DNS-only (grey cloud) so GitHub could issue a custom-domain certificate. That certificate had not been issued after about 100 minutes (direct origin still presented `CN=*.github.io`). On 2 Dec 2026 they were switched to proxied so the already-active Cloudflare edge certificate could serve the site immediately. This is reversible: set `proxied` back to false on the same records, or roll the apex back to the tunnel as below.
- Do **not** change the zone-wide SSL/TLS mode to work around HTTPS. That would affect other hostnames in the zone.
- Other hostnames (`grok`, `apps`, `b`, `h`, `guac`, `vpn`, `msft`, mail records, and the Cloudflare tunnel itself) are not managed from this repo and must not be changed as part of a homepage deploy.

Current GitHub Pages DNS records (zone id `4b9ee3244d010b08545e44d4a65e3c31`, all proxied, TTL Auto):

- `A purnell.dev` → `185.199.108.153` id `20d0d1cc673ad1e621f5ce9c29de0624`
- `A purnell.dev` → `185.199.109.153` id `a2d34a42dede23d54df2c2347ef6a5f3`
- `A purnell.dev` → `185.199.110.153` id `48f8f7c0dab8958c09ee3b28933cc89b`
- `A purnell.dev` → `185.199.111.153` id `b8eaf90a8e105a37ee7b52c44be5ccbb`
- `AAAA purnell.dev` → `2606:50c0:8000::153` id `7d3c249d189c9bd730bdf6b092c8444a`
- `AAAA purnell.dev` → `2606:50c0:8001::153` id `a38bdf1a728bb19426443a20d4a55a04`
- `AAAA purnell.dev` → `2606:50c0:8002::153` id `fbe2c6e0be6aa98ea2c52204cd4a5263`
- `AAAA purnell.dev` → `2606:50c0:8003::153` id `7538a91c60f16d7c0c50485750137ec8`
- `CNAME www.purnell.dev` → `branpurn.github.io` id `3cff14713e61bea5fa87cc408852bc76`

`https://www.purnell.dev` presents a valid Cloudflare certificate for `*.purnell.dev`. GitHub Pages may 301 `www` to `http://purnell.dev/`; browsers honor HSTS on `.dev` and upgrade that to `https://purnell.dev/`.

## Deploy

Commit and push to `main`. GitHub Pages publishes automatically.

## Rollback: restore the Cloudflare tunnel for the apex

Before the GitHub Pages cutover, the apex was a proxied CNAME to the existing Cloudflare tunnel, and `www` was a proxied CNAME to the apex. The tunnel (`0d1031f0-bca9-44c9-8eeb-b00a8e428aa7`) and its ingress rule for `purnell.dev` were left in place on purpose. Do not delete the tunnel when rolling back. Do not change MX, TXT, or any hostname other than `purnell.dev` and `www.purnell.dev`. Do not change the zone-wide SSL/TLS mode.

To undo only the orange-cloud change and return these nine records to DNS-only (grey cloud), set `proxied` to false on the IDs listed above. The public edge will then present GitHub's certificate again, which is `CN=*.github.io` until GitHub issues a custom-domain cert. Because `.dev` is HSTS-preloaded, do not leave the site on grey cloud unless that custom-domain certificate is already valid.

Previous records before the Pages cutover (record IDs will change if recreated):

- Apex: `CNAME purnell.dev` → `0d1031f0-bca9-44c9-8eeb-b00a8e428aa7.cfargotunnel.com`, proxied (orange cloud), TTL Auto (1). Previous record id: `fa1942c92f739e731b75196dcee54f39`.
- www: `CNAME www.purnell.dev` → `purnell.dev`, proxied (orange cloud), TTL Auto (1). Previous record id: `3cff14713e61bea5fa87cc408852bc76`.
- Cloudflare zone id: `4b9ee3244d010b08545e44d4a65e3c31`.

Steps to point the apex back at the tunnel:

1. In Cloudflare DNS for `purnell.dev`, delete the GitHub Pages A and AAAA records for the apex `purnell.dev` (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and `2606:50c0:8000::153` through `2606:50c0:8003::153` if present).
2. Recreate `CNAME purnell.dev` → `0d1031f0-bca9-44c9-8eeb-b00a8e428aa7.cfargotunnel.com`, proxied, TTL Auto.
3. Change `CNAME www.purnell.dev` back to `purnell.dev`, proxied, TTL Auto (replace the `branpurn.github.io` target).
4. Leave the tunnel and its `purnell.dev` ingress rule running on the workstation (`web-server/cloudflare` and `web-server/nginx-web-server` in the private `branpurn/purnell.dev` repo). After DNS reverts, the tunnel origin will serve whatever `websites/purnell.dev/index.html` is on that machine; pull `main` there if you want the same LLC footer on the rolled-back origin.
5. Optional: remove the `purnell.dev` and `www.purnell.dev` custom domains from this GitHub Pages site so GitHub stops issuing a certificate for them.

The homepage at `https://branpurn.github.io/purnell.dev-site/` remains available even after a DNS rollback.
