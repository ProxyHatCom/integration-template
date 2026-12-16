# AGENTS.md — <tool>-proxyhat

Copy to the repo root and fill in the `<…>` parts. Keep it under 40 lines.

## What this is
`<tool>-proxyhat` routes <tool> through the ProxyHat residential/mobile gateway
(`gate.proxyhat.com`: HTTP `8080`, SOCKS5 `1080`; use `socks5h://` where the client supports it (Chromium/Playwright/Puppeteer don't — use `http://`)).
It depends on the `proxyhat` SDK for the username grammar; do not re-implement it.

## Install and test
- `<install command>`
- `<test command>` (network and SDK API are mocked)

## Credentials (env fallbacks)
`PROXYHAT_API_KEY` (auto-picks an active sub-user) or `PROXYHAT_USERNAME` + `PROXYHAT_PASSWORD`;
`<other env vars this package reads>`.

## Traps
- Traffic is counted in decimal bytes: 1 GB = 10^9 bytes, never 1024^3.
- A city is valid only together with a region (`region="california", city="los_angeles"`); a bare city is unresolvable.
- One sticky `sid` per worker / parallel client. One sid saturates at about 4-5 parallel tunnels and the gateway then refuses connections. For search or scraping at volume, leave the sid out (rotating).
- Auto-picked sub-user must be `lifecycle_status == "active"`, not provisioning; `traffic_limit == 0` on a limited sub-user means no traffic, not unlimited.
- Never commit credentials; read them from the environment.

## Docs
https://docs.proxyhat.com/connecting (full username grammar), https://proxyhat.com
