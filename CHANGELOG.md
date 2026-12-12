# Changelog

All notable changes to `@meddleware/docs` are documented here.

## [Unreleased]

## [0.0.61] - 2026-12-12

- The head advertises the platform's updates feed (RSS, JSON Feed and Atom) on every page (FU-0188).

## [0.0.60] - 2026-12-10

- Moves to the republished testnet packages (`@meddleware/access-gate-client` 0.0.17, `@meddleware/sealed-storage-client` 0.0.30, FU-0244), `@meddleware/frontend-config` 0.0.21 with the documentation lint on, and Playwright 1.66 (FU-0152); the CI font step no longer needs python3. The testnet on-chain ids in the pages follow the republish.

## [0.0.59] - 2026-12-10

### Added

- The Status and roadmap page lists the roadmap snapshot signer's address (testnet) as an independent source to compare with, and says how a replacement is announced (FU-0074).

### Fixed

- The FAQ said Token Issuance needs about 2.5 SUI; the wallet needs about 3.5 SUI (2 SUI fee plus up to 1.5 SUI of gas), as the walkthrough says (FU-0250).
- Spelling (D117, FU-0064): The access-gate on-chain pages say `Meddleware` (they said `MeddleWare`).

## [0.0.58] - 2026-12-06

### Fixed
- Token Issuance pages state the real network gas of a coin publish: about 1.05 SUI (measured on testnet and mainnet on 2026-12-06; it was about 0.02 SUI), the app allows up to 1.5 SUI as a budget, and a wallet needs about 3.5 SUI with the 2 SUI platform fee.

## [0.0.57] - 2026-12-06

### Added
- A sitemap (`/sitemap.xml`, written by VitePress at build time) and a `Sitemap:` line in `robots.txt`; site-level Open Graph tags.
- `llms.txt` tells an agent to read which network a tool runs on from the overview notice or the dashboard, not to assume it.

## [0.0.56] - 2026-12-05

### Added
- Every page's footer carries the trading disclosure a company's website must show ("Meddleware is a trading name of Meddleware Ltd,
  registered in England and Wales, company no. 17599393. Registered office: …" and a contact address), from `@meddleware/vitepress-theme` 0.0.10.
- "How we treat your data" says who "we" are (the company's particulars) and gives the privacy address, `privacy@meddleware.co.uk`.

### Fixed
- "Security and privacy", Legal notices: it said every footer links to the copyright and copyleft notices, which was not true (the footer's
  Kopimi mark links to the Kopimi notice). It now names the company, the footer's disclosure and contact address, the Kopimi notice, and the
  privacy address.

### Changed
- `@meddleware/vitepress-theme` ^0.0.10, `@meddleware/ui` ^0.1.49 and `@meddleware/design-tokens` ^0.1.16.

## [0.0.55] - 2026-11-27

- Documentation pass (workspace documentation standard): every code file has a header and line-level comments, every declaration a doc comment; `CONTRIBUTING.md` and `AGENTS.md` are new. The files synced from `@meddleware/frontend-config` now carry that package's commented templates (`npx mw-sync --write`). The npm-publish workflow's "not configured" warning had a garbled word and now reads "npm publishing is not configured". The built site is identical to the previous commit's.

## [0.0.54] - 2026-11-20

- The guides follow the apps' labels (copy standard, 2026-11-20): Access Gate's pass fields and options, Sealed Storage's "Your pass ID", Treasury's "Platform fee rate", "Gates", "Passes sold" and "Passes used" (the guide named counters the app no longer showed), and the network fee instead of gas.

## [0.0.53] - 2026-11-20

- **Meddleware guides** (copy review 2, approved 2026-11-20): a purpose-led home page; "Start here" (what Meddleware is, how we treat
  your data, leaving with your data); the tools listed as "Available now", each naming what it runs on; the treasury in the footer
  (vitepress-theme 0.0.7 `footerLinks`). Security and privacy: browser storage described as it is since D134.
- CI: `HOME=/root` is set on the browser-test command only, not the whole job, so the runner no longer warns that it cannot read
  `/root/.docker/config.json`.
- `overrides.chrome-launcher: ^1.2.3`: Lighthouse CI (`@lhci/cli` 0.16.1, the newest) still asks for chrome-launcher 0.13, which pulls
  the deprecated `rimraf` 3, `glob` 7 and `inflight`; 1.2.3 drops them and Lighthouse CI runs unchanged (checked locally). Remove the
  override when `@lhci/cli` moves to chrome-launcher 1.

## [0.0.52] - 2026-11-19

- **Security:** the image is built on static-server 0.1.13 (Go 1.26.11), which fixes CVE-2026-97054 (HIGH, `net/http`) found in
  the 0.1.12 server by the release scan.

## [0.0.51] - 2026-11-19

- Shared packages for the storage rule (D134): nothing is stored before the visitor acts (`@meddleware/ui` remembers the colour
  mode only when asked, `wallet-adapter` keeps a chosen network for the tab only, the docs theme stores no colour mode, expired upload
  records are swept); `e2e/storage.spec.ts` checks it on every build.

## [0.0.50] - 2026-11-13

The Walrus pages state both epoch lengths (14 days on mainnet, one day on testnet); @meddleware/ui 0.1.43, frontend-config 0.0.10.

## [0.0.49] - 2026-11-12

### Changed

- The company mark (the Kopimi "K") is in the navigation bar, and the site has the Meddleware icon set (`favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`): all provided by `@meddleware/vitepress-theme` 0.0.5. The site's own `docs/public/favicon.svg` is removed, and the site loads no Inter font files.
- The image's Content-Security-Policy no longer allows external images (`img-src 'self' data:`, from `mw-sync` with `@meddleware/frontend-config` 0.0.8); no page loads an external image, so nothing changes for readers.
- The "For developers" links at the end of the Treasury and Token Issuance reference pages go to the new developer pages (Treasury data and the read indexer; the token template and the deploy flow), and the Walrus Storage, Sealed Storage and Access Gate links add the SDK overview of the developer site.
- Takes `@meddleware/ui` ^0.1.42, `@meddleware/vitepress-theme` ^0.0.5 and `@meddleware/frontend-config` ^0.0.8.

### Added

- `tests/dist.test.mjs` checks the built site: the icon set and manifest are shipped and linked from every page (exactly one svg icon link), the mark is in the navigation bar, there is no font file or font preload, and no page or stylesheet loads anything from another origin. It is skipped when `dist/` is absent; CI runs it after the build with `REQUIRE_DIST=1`.
- Tests for the "For developers" pointers (each reference page, and every link to the developer site resolving to a page there when the dev-site checkout is next to this repo).

### Internal

- The workflows set `DO_NOT_TRACK: "1"`.
- The package-contents test allows 30 s for `npm pack`, which exceeded the default 5 s when the other test files ran alongside.

## [0.0.48] - 2026-11-08

### Fixed

- Token Issuance pages said the coin name is permanent. The symbol and decimals are; the name, description and icon can be changed by the metadata capability holder unless the metadata is frozen (the Sui coin registry allows it). The on-chain pages come from template 1.0.14.

## [0.0.47] - 2026-11-07

### Added

- User pages: Token Issuance (overview, walkthrough, reference), Dashboard, Status and roadmap, Questions and troubleshooting (with the messages the apps show), Glossary, Fees (every fee, current default, who receives it, from the cost model) and Security and privacy (custody, what Meddleware can and cannot see or do, the Sealed Storage trust model, data handling, legal notices).
- `NetworkNotice` (home and getting started): "Live on Sui testnet; mainnet is coming." or "Live on Sui testnet and mainnet.", read from `docs/.vitepress/network.json`, which `npm run gen:network` writes from the clients' deployment records and CI checks (`npm run check:network`). Every other page says "testnet" and points to it.
- Tests: the notice and its wording; every page has a title and description, is in the sidebar, and claims no live mainnet; banned developer wording stays off the pages.

### Changed

- Content reviewed against the apps: the Walrus Storage, Sealed Storage and Access Gate walkthroughs now use the real tab, step and button labels (Encrypt, Decrypt and Unlock are separate tabs; credits; Permanent; Show cost then Extend), the real fees and limits, and the real messages. Corrected: the public Walrus relay is a fallback only while Meddleware's relay is unavailable (a wallet without a pass is asked to buy one), and the Access Gate console is for gate owners (buyers purchase in the seller's app).
- The reference pages keep the user-level facts (settings, fees, limits, permanent rules, messages, identifiers); developer detail (wire formats, JSON object shapes, event and function names, SDK types) is replaced by a short "For developers" link to the developer site.
- The "Coming soon" navigation entries, the stub page for other blockchains and the retired DAO page are gone; the navigation lists the tools, fees, security and privacy, help and the developer site. Home, `llms.txt` and page titles use the user-facing wording ("gate owner", "Meddleware").
- Build scripts now come from `@meddleware/vitepress-theme` 0.0.3 (`mw-gen-onchain`, `mw-check-onchain-ids`, `mw-gen-llms-full`, `mw-check-dist-no-audit`) and `@meddleware/frontend-config` 0.0.7 (`mw-audit-gate`, `mw-third-party-licenses`, `mw-check-csp-inline`, `mw-sync`); the local copies and their tests are removed, and a test runs the on-chain id check against the real pages.
- Takes `@meddleware/ui` ^0.1.40 and the reworded on-chain pages of `@meddleware/access-gate-sui` 0.0.12 and `@meddleware/token-issuance-template-sui` 1.0.12.
- The sidebar keeps a focused item out from under the navigation bar when it scrolls (WCAG 2.4.11): provided by `@meddleware/vitepress-theme` 0.0.4, so the site carries no stylesheet of its own.
- The browser tests cover eleven pages (new: getting started, walkthrough, Token Issuance, fees, security, FAQ, glossary).

## [0.0.46] - 2026-11-06

### Changed

- Takes `@meddleware/ui` ^0.1.39 (the tab list items use `role="none"`) and the Dependabot merges of 2026-11-06: image bases `static-server` 0.1.12 and a refreshed `node` build image, and newer dev tools.

## [0.0.45] - 2026-11-05

### Fixed

- The footer's legal links are no longer hidden behind the fixed sidebar (`@meddleware/vitepress-theme` 0.0.2); VitePress 2.0.0-alpha.21.
- Two reference pages label the signed access message v3, as the message string is.

### Added

- `npm run check:csp` runs in CI: every inline script of the build is allowed by the image's CSP (it also refuses `'unsafe-inline'` and an empty build).

### Changed

- Dependency alignment: `@meddleware/ui` ^0.1.38 (form-field edge contrast, sticky-offset and focus-not-obscured fixes), `@meddleware/design-tokens` ^0.1.13, `@meddleware/web-utils` ^0.0.2 and `@meddleware/frontend-config` ^0.0.2.

## [0.0.44] - 2026-10-31

- Shared VitePress theme and accessibility gates

## [0.0.43] - 2026-10-30

- Dependency updates (minor and patch groups) and workflow action bumps. No source change.

## [0.0.42] - 2026-10-30

- Point the developer-docs and indexer links at the machine zone (ADR-0005); current @meddleware packages.

## [0.0.41] - 2026-10-24

### Changed

- Reference pages: the access message is `access-gate-gateway:access:v3`; the Move package is `sealed_storage` (ADR-0004).
- `robots.txt`, a curated `llms.txt` and a generated `llms-full.txt` (the whole site in one file, built after `vitepress build`).

## [0.0.40] - 2026-10-24

### Fixed

- The link to the gateway guide reads "Deploy the access-gate gateway" (it still said "NFT gate gateway").

## [0.0.39] - 2026-10-24

### Changed

- Dependencies on the latest package releases (`access-gate-sui` 0.0.9, `access-gate-client` 0.0.11, `access-gate-gateway-client` 0.0.20, `ui` 0.1.33); generated pages use the renamed package and service names (ADR-0003).

## [0.0.38] - 2026-10-24

### Fixed

- The image publish workflow pushed to the old repository name (`docs`); it now publishes `docs-site`, the name `config/images.yaml` pins. No code change.

## [0.0.37] - 2026-10-24

### Changed

- Renamed from `docs` to `docs-site` (workspace naming convention, `docs/architecture/ADR-0003-naming.md`). No code change beyond names, paths, hostnames and dependency names; the history below keeps the old names.

## [0.0.36] - 2026-10-22

### Security

- The image's Content-Security-Policy is `connect-src 'self'` (was `'self' https:`): the site's local search and footer load same-origin files only. A headless Chromium probe against the built site under the new policy found search results and the footer working with zero violations, and a deliberate cross-origin `fetch` is blocked. A test pins the directive.

## [0.0.35] - 2026-10-22

### Changed

- Image base: static-server 0.1.11 (Go 1.26.10 standard library, CVE-2026-111943, so the scan-before-sign gate passes)

## [0.0.34] - 2026-10-19

### Changed

- Access Gate and Treasury pages quote the re-priced platform defaults (workspace cost model, decision D57): a
  0.0005 SUI commission floor (minimum paid price 0.005 SUI) and a 1 SUI free-gate fee. Release together with
  `@meddleware/access-gate-sui` 0.0.7 and `@meddleware/walrus-client` 0.0.29 (generated on-chain and API pages).

## [0.0.33] - 2026-10-18

### Added

- Build-time drift check `scripts/check-onchain-ids.mjs`: the build fails when a hand-written page carries a `0x…` id that is not a current testnet id in the `deployments` of `@meddleware/access-gate-client` / `@meddleware/seal-client`, or when a "Deployed identifiers" reference page lacks one of its required ids; `scripts/check-dist-no-audit.mjs` fails the build if an audit page reaches `dist/`
- A `test` script (vitest) covering both checks and the npm package contents; CI runs it

### Changed

- Dependencies: walrus-client 0.0.28, sui-token-template 1.0.9, nft-gate-client 0.0.17, seal-client 0.0.20, access-gate-client 0.0.9, design-tokens 0.1.10 and the other first-party and tooling dependencies; image base static-server 0.1.8
- The npm release gate calls the full CI workflow (`node-ci.yml`), as the image release does
- The Access Gate and Walrus Storage reference pages describe the v2 audience-bound access-proof message (`nft-gate:access:v2`); the Walrus reference result shapes match walrus-client 0.0.28; the "forthcoming developer documentation" notes link to the developer site
- `SECURITY.md` scope names the on-chain generator and the build checks

### Fixed

- The internal audit tree (`docs/audit/`) is excluded from the npm package

## [0.0.32] - 2026-10-09

### Changed

- Release gate: the release runs the full CI workflow, the image is scanned (fixable CRITICAL/HIGH fail) before it is signed, third-party licence notices are served at /THIRD_PARTY_LICENSES and the lockfile ships in the image for SBOM tools

## [0.0.31] - 2026-10-09

### Changed

- Testnet identifiers now match the 2026-10-09 publications (the previous release built without its docs edits); the audit file is excluded from the site

## [0.0.30] - 2026-10-09

### Changed

- Image base static-server 0.1.7 (Go 1.26.9) and an explicit non-root USER; merged tooling updates; the audit file is excluded from the site (srcExclude)

## [0.0.29] - 2026-10-09

### Changed

- On-chain pages follow sui-token-template 1.0.8: the supply and metadata policies are applied by the coin's own init and recorded in the coin registry

## [0.0.28] - 2026-10-09

### Changed

- Testnet identifiers and API reference follow the 2026-10-09 publications (access-gate-client 0.0.8, seal-client 0.0.19, access-gate-sui 0.0.6, seal-policies-sui 0.0.7); the pass kind and soulbound flag are documented as fixed at creation; image base static-server 0.1.6

## [0.0.27] — 2026-10-08

- Access Gate reference: public full nodes keep events for days, not "~3 months" (measured: about
  5½ days on testnet); the sui-indexer is what keeps history for the apps.

## [0.0.26] — 2026-10-08

- API reference generated from `@mysten/seal` 1.4.17 and `@mysten/walrus` 1.2.32, the versions the
  SDK clients use (the site pinned older ones).

## [0.0.25] — 2026-10-03

- **Treasury** section (`/blockchain/sui/treasury/`, overview and reference) replaces the DAO section,
  matching the live Treasury console; the DAO page is a short "retired" note. The reference lists the
  `PlatformConfig` fields the console reads, the commission formula, the total-balance rule and the
  two events it shows (the Burned event was never read).
- Tool tables link the dashboard (`dash.`), Token Deployer and Treasury; the retired `sui-dao.` and
  the never-deployed `sui.` hub are gone.
- Served with clean URLs and a real 404 page (static-server 0.1.4 `CLEAN_URLS`, `NOT_FOUND_PAGE`):
  a direct visit to a page returns that page, and an unknown path returns 404 instead of the home
  page with 200.
- `@meddleware/*` dependencies at their latest versions.

## [0.0.24] — 2026-10-02

- Access Gate and Sealed Storage references from `@meddleware/access-gate-client` 0.0.3 (`toU64`,
  `readIndexerEvents`; parsers return `null` for a malformed object) and `@meddleware/seal-client`
  0.0.13.

## [0.0.23] — 2026-10-02

- Wire-protocol reference from `@meddleware/nft-gate-client` 0.0.14: `fetchChallenge` takes
  `timeoutMs` (10 s default) and requires an `https:` gateway host. Walrus reference from
  `@meddleware/walrus-client` 0.0.22.
- Ships the brand favicon (`/favicon.svg`).

## [0.0.22] — 2026-10-02

- Testnet identifiers: the version-gated `access_gate` `0xa55789…` (`PlatformConfig` `0x53a325…`) and
  `seal_policies` `0x61c4aa…` (with its `PolicyConfig` `0xa5013e…`); the DAO reference shows the
  `PlatformConfig.version` field. On-chain pages from `@meddleware/access-gate-sui` 0.0.5 and
  `@meddleware/seal-policies-sui` 0.0.6.
- Current SDKs in the generated references: `access-gate-client` 0.0.2, `seal-client` 0.0.11,
  `nft-gate-client` 0.0.13 (the wire-protocol package only), `walrus-client` 0.0.21.
- The generated wire-protocol reference (`access-gate/wire-api/`) is git-ignored like the other
  generated API pages.

## [0.0.21] — 2026-10-01

- Runs on static-server 0.1.3 (per-response CSP script nonce for Cloudflare JavaScript
  Detections, HSTS, Permissions-Policy).
- `@meddleware/seal-client` 0.0.10 (seal_policies v2 in the generated references); dropped the
  duplicate devDependency entry.

## [0.0.6] — 2026-09-18

Landing page and sidebar polish.

- Shortened tagline to "Built to work with leading blockchain ecosystems."
- Removed hero action buttons (redundant with the feature cards below)
- Added an accented brand-colour prompt ("Select a blockchain below…") where the buttons were,
  injected via the `home-hero-actions-after` VitePress layout slot
- Moved DAO sidebar section to the bottom (below Access Gate)
- All tool sidebar sections now start collapsed (`collapsed: true`); VitePress auto-opens the
  section containing the active page

## [0.0.5] — 2026-09-17

CI type-check fix and docs referencing.

- Fixed `TS18003: No inputs were found` by replacing `"include": ["docs/.vitepress", "scripts"]`
  with an explicit glob `"include": ["docs/.vitepress/**/*.ts"]`; `scripts/` has no `.ts` files
  so its presence caused TypeScript to find zero inputs in some CI environments
- Added `homepage` in `package.json` pointing to `https://docs.meddleware.co.uk/`

## [0.0.4] — 2026-09-17

Heading cleanup and naming improvements.

- Renamed `using.md` → `walkthrough.md` across all three tool sections (Walrus Storage, Sealed Storage, Access Gate); URLs updated accordingly
- Replaced all `# Feature — noun` H1 patterns with clean unhyphenated titles (`# Using Walrus Storage`, `# DAO reference`, `# Sealed Storage policies`, etc.)
- Sidebar and "Next" section links updated to "Walkthrough"
- Removed "fundraising/" qualifier from DAO governance placeholder copy

## [0.0.3] — 2026-09-17

Restructured to a blockchain-agnostic architecture with Sui as the first active chain.

- All Sui content moved under `/blockchain/sui/` URL hierarchy
- New blockchain-agnostic home page — hero + Sui card + "more blockchains coming soon" card
- New `/blockchain/` chain picker landing page
- New `/blockchain/sui/` Sui section landing page
- Navbar: `Blockchain` dropdown (Active / Coming soon groups) + `Sui Tools` dropdown
- Sidebar: per-path keyed — full Sui sidebar under `/blockchain/sui/`, minimal chain sidebar under `/blockchain/`
- Removed all references to the inactive `dev.meddleware.co.uk` URL; replaced with "forthcoming developer documentation"
- Bumped gen-api autodoc output paths to match new `/blockchain/sui/` hierarchy

## [0.0.1] — 2026-09-17

Initial release. VitePress documentation site for `docs.meddleware.co.uk` covering the four
Meddleware Sui tools: DAO, Walrus Storage, Sealed Storage, and Access Gate.

- Hand-authored narrative (what/how/when) for all four tools
- Auto-generated SDK API reference via TypeDoc (walrus-client, seal-client, nft-gate-client)
- On-brand via `@meddleware/design-tokens` (Oxblood/Indigo/Gold)
- Local search across all sections
- Dark-first appearance
