# Integration definition-of-done

Copy this into the PR/issue for each new `<tool>-proxyhat`.

## Package
- [ ] Named `<tool>-proxyhat` (npm may scope `@proxyhat/<tool>`); repo `ProxyHatCom/<tool>-proxyhat`.
- [ ] Depends on `proxyhat` SDK; upstream tool is a **peer dependency** (not bundled, not forked).
- [ ] MIT `LICENSE` (© ProxyHat), `.gitignore`.

## Depth (must have, not just a proxy URL)
- [ ] Plugs into the tool's first-class extension point (middleware / provider / plugin / transport / loader).
- [ ] Geo targeting: country + region + city + filter.
- [ ] Sticky sessions **and** rotation; session→pinned-IP mapping where the tool has sessions.
- [ ] Per-request / per-item targeting override where the tool allows it.
- [ ] Credentials: `apiKey` (auto-pick active sub-user) OR explicit `username`/`password`; env fallbacks; `subUser` selector.
- [ ] Reuses the SDK's connection helpers — no re-implemented username grammar.

## Quality
- [ ] Tests mock the network + the SDK API; cover URL/config building, sticky vs rotating, geo, credential resolution.
- [ ] `README.md`: title + one-liner (UTM `campaign=<tool>`), badges (CI, compat, npm/PyPI, MIT), Why / Install / Quick start / Credentials / Targeting / How it works / License.
- [ ] One runnable `examples/`.
- [ ] Lint + build + tests green locally **and** in CI.

## Autonomy
- [ ] `renovate.json` (auto-merge dep bumps on green CI).
- [ ] `.github/workflows/ci.yml` (lint + test matrix + build; publish on Release/tag).
- [ ] `.github/workflows/compat.yml` (weekly test vs `<upstream>@latest`; opens an issue on failure).

## Distribution & visibility
- [ ] Repo topics: `proxyhat`, `proxy`, `<tool>`, `residential-proxy`, `web-scraping`.
- [ ] Added to `ProxyHatCom/.github` → `integrations.json` (drives the org-profile showcase).
- [ ] Upstream PR opened where the tool maintains a provider list (Crawlee, browser-use, Sherlock, ProjectDiscovery…).
- [ ] Release cut → package published (Brad).
