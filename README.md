# purnell.dev

Public GitHub Pages source for the [purnell.dev](https://purnell.dev) homepage (Purnell Dev LLC).

This repo holds only the static homepage. Server and tunnel config stays in the private [branpurn/purnell.dev](https://github.com/branpurn/purnell.dev) repo and is not used for the live apex site.

## How it is served

- GitHub Pages, branch `main`, path `/`, custom domain `purnell.dev` (and `www.purnell.dev`).
- Cloudflare DNS for the zone `purnell.dev` points the apex at GitHub Pages (A/AAAA records, DNS-only / grey cloud) and `www` at `branpurn.github.io` (CNAME, DNS-only).
- Other hostnames (`grok`, `apps`, `b`, `h`, `guac`, `vpn`, `msft`, mail records, and the Cloudflare tunnel itself) are not managed from this repo and must not be changed as part of a homepage deploy.

## Deploy

Commit and push to `main`. GitHub Pages publishes automatically.

## Rollback: restore the Cloudflare tunnel for the apex

Before the GitHub Pages cutover, the apex was a proxied CNAME to the existing Cloudflare tunnel, and `www` was a proxied CNAME to the apex. The tunnel (`0d1031f0-bca9-44c9-8eeb-b00a8e428aa7`) and its ingress rule for `purnell.dev` were left in place on purpose. Do not delete the tunnel when rolling back. Do not change MX, TXT, or any hostname other than `purnell.dev` and `www.purnell.dev`.

Previous records (record IDs will change if recreated):

- Apex: `CNAME purnell.dev` → `0d1031f0-bca9-44c9-8eeb-b00a8e428aa7.cfargotunnel.com`, proxied (orange cloud), TTL Auto (1). Previous record id: `fa1942c92f739e731b75196dcee54f39`.
- www: `CNAME www.purnell.dev` → `purnell.dev`, proxied (orange cloud), TTL Auto (1). Previous record id: `3cff14713e61bea5fa87cc408852bc76`.
- Cloudflare zone id: `4b9ee3244d010b08545e44d4a65e3c31`.

Steps:

1. In Cloudflare DNS for `purnell.dev`, delete the GitHub Pages A and AAAA records for the apex `purnell.dev` (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and `2606:50c0:8000::153` through `2606:50c0:8003::153` if present).
2. Recreate `CNAME purnell.dev` → `0d1031f0-bca9-44c9-8eeb-b00a8e428aa7.cfargotunnel.com`, proxied, TTL Auto.
3. Change `CNAME www.purnell.dev` back to `purnell.dev`, proxied, TTL Auto (replace the `branpurn.github.io` target and turn the proxy back on).
4. Leave the tunnel and its `purnell.dev` ingress rule running on the workstation (`web-server/cloudflare` and `web-server/nginx-web-server` in the private `branpurn/purnell.dev` repo). After DNS reverts, the tunnel origin will serve whatever `websites/purnell.dev/index.html` is on that machine; pull `main` there if you want the same LLC footer on the rolled-back origin.
5. Optional: remove the `purnell.dev` and `www.purnell.dev` custom domains from this GitHub Pages site so GitHub stops issuing a certificate for them.

The homepage at `https://branpurn.github.io/purnell.dev-site/` remains available even after a DNS rollback.
