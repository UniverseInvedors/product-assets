# product assets

> Universe Invedors product dossier — auto-generated from the live commercial registry (owner-verified), the 44-game portal catalog, and session-verified store staging evidence. Repo: `UniverseInvedors/product-assets`.

## 1. Identity
- **Product**: product assets
- **Registry ID**: `product-assets`
- **Category**: Product / Platform Component
- **Status**: PRODUCTION
- **Primary language**: HTML
- **Priority tier**: P1+
- **Opportunity score**: scored in ops scorecards

## 2. Purpose — what this product is, A to Z
Public product showcase pages and marketing images for Universe Invedors



In the ecosystem this product serves as shared production infrastructure that the revenue-bearing products depend on. It is developed and operated under the Ganesha multi-agent production system (VISHNU web/growth, BRAHMA Android, LAKSHMI revenue, SHIVA verification lanes), with every claim traceable to a scorecard entry in `universe-invedors-ops`.

## 3. Technology & architecture
HTML-based component integrated with the shared TypeScript/HTML5 platform core.

Architecture notes:
- **Privacy-first**: client-side processing wherever feasible; no server-side data retention on utility products (GDPR/DPDPA aligned).
- **Global edge delivery**: Cloudflare Pages custom domains with security headers (`_headers`), CSP, HSTS, and sitemap/robots/app-ads.txt fully managed.
- **Shared runtime**: locale/theme/consent/ad/auth/revenue SDKs are loaded same-origin (`/js/*`) with CORS `*` for cross-product embedding.

## 4. APIs — provided to and consumed from other Universe Invedors products

### APIs provided to other products
- Product-level integration runs through the shared ecosystem surface: auth (`UniverseAuth`), revenue (`UniverseRevenueSDK`), ads orchestration, consent, and the ecosystem bar — see the platform table below.

| SDK file | Global surface | Purpose |
|---|---|---|
| `/js/universe-core.js` | `window.GANESHA_CORE` — applyLocale, applyTextBindings, applyTheme, detectDefaultLocale/Theme, ensureLocaleFont, getPerfProfile, mountControls | Shared runtime shell: locale, theme, performance profile, control mounting |
| `/js/universe-auth.js` | `UniverseAuth` — init, getSession, isSessionValid, isPhoneVerified, loginWithPasscode, handleUniverseCredential, injectStyles, isInternalBrowser | Universal login (Google Identity + passcode) across every product |
| `/js/universe-revenue-sdk.js` | `UniverseRevenueSDK` (+ gtag bridge) | Checkout, Gumroad/checkout links, Xsolla wiring, revenue events |
| `/js/universe-ad-orchestrator.js` | `__UNIVERSE_AD_ORCH__`, `__universeCanShowInterstitial`, `__universeRecordInterstitial`, `__universeShowInterstitialIfAllowed` + getAdsterraKey, getCanonicalHost, hasAdvertisingConsent, isAdsterraSite/isGameSite/isMainSite, ensureConsentLoaded, disableLegacyProviderTags | Consent-aware ad mediation across Adsterra (4 units), MG Ads, legacy tags |
| `/js/universe-consent.js` | `__UNIVERSE_CONSENT__` — init/read/save/apply/build, gtagSafe | GDPR/DPDPA consent store + safe gtag |
| `/js/universe-ecosystem-bar.js` | `__UNIVERSE_ECO_BAR_LOADED__` — mount, getCurrentProduct, getSID | Cross-product navigation bar + session identity |
| `/js/universe-google-sync.js` | createSyncClient, initGoogleOneTap, setGoogleToken, save/restore/readLocal, safeNamespace | Google One-Tap + cloud save/sync |
| `/js/universe-smart-ux.js` | `UniverseSmartUX` — init, activateItem, fuzzyScore, buildPaletteDOM, closePalette, getTheme, initKeyboardShortcuts | Command palette + keyboard UX layer |
| `/js/universe-lead-popup.js` | popup lifecycle | Lead capture overlay |

## 5. Store readiness & distribution channels

| Store / Channel | Status |
|---|---|
| Web (Cloudflare Pages) | Web build available; portal embed pending |
| Microsoft Store (WebView2/MSIX) | Not yet staged for Microsoft Store |
| Google Play (AAB) | N/A (non-mobile product) |
| GameDistribution | N/A |
| CrazyGames | N/A |
| Gumroad (source/commercial) | Sellable as source/commercial license (Gumroad storefront wired; e.g., live listing `dllgxk` $29 on PDF tool) |
| itch.io | Packaging-ready; upload blocked on owner itch.io login |
| Xsolla (in-portal) | Available via portal checkout |

Future channel unlocks (owner actions): itch.io login for upload; Unity Cloud Tipalti payout setup; PhonePe Appstore listing submission; Microsoft Store final icon/banner master assets per the Single Master Asset rule (one HD 3D icon + one HD banner per product reused across all stores).

## 6. Monetization & pricing
- **Models**: Ecosystem premium tier, ad-supported free tier
- **Pricing tiers**:
| Tier | Scope | Price |
|---|---|---|
| Developer License | 1 developer, internal use | $89–$150 one-time |
| Commercial License | Unlimited users, single product | $89–$229 one-time |
| Agency License | Resell to clients, rebrandable | $229–$499 one-time |
| Enterprise White-Label | Full source + rebranding | $499–$999 one-time |
| SaaS API Subscription | Hosted AI API | $29/month base |
| Enterprise Deployment | Custom Cloud Run + SLA | $999–$5,000 setup |
- **Ad inventory**: Adsterra (Banner 300x250 + Native Banner + Social Bar per top domain, consent-gated), MG Ads H5 SDK on staged Windows builds, GameDistribution revenue share on approved titles.

## 7. Scores & quality gates
- see product scorecard in universe-invedors-ops
- Runtime visual QA (playable web titles): Playwright WebGL capture at 1280×720 with Pillow pixel analysis (whiteout/blank/error checks) — flagship batch passed 41/41 with 0 errors.
- Deep web audit 2026-12-25/26: apex CSS/_next/services MIME fixes deployed to production (`games-universeinvedors` main); cross-origin SDK loads closed by same-origin localization on `pdf.universeinvedors.tech` and `astrologersubrata.in`.

## 8. Operations & ownership
- **Org**: Universe Invedors (Founder & CEO: Sourav Mukherjee).
- **Coordination bus**: `universe-invedors-ops` issue #19 (cross-laptop GANESHA command house).
- **Deploy pipeline**: authorized Cloudflare Wrangler (`pages deploy … --branch main` — preview-branch deploys do NOT serve custom domains).
- **Registries**: `COMMERCIAL_INVENTORY.json` (apex repo), `MASTER_RESOURCE_REGISTRY.json` (revenue-os), `UNIVERSE_INVEDORS_MASTER_EMPIRE_MAP.md` (ops).

---
*Generated by VISHNU (WEB-OPS-02) README modernization pass — 2026-12-26. Update the registry files, not this prose, when product facts change.*
