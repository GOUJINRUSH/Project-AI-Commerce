# T01 — Storefront architecture feasibility (2026-12-25)
Owner approved signature interaction direction from D06 and requires deep source-backed technical research with repository save/readback each turn. No platform selection yet.
## Evidence
- https://shopify.dev/docs/storefronts/themes/best-practices/performance — server-render essential HTML/Liquid, eager LCP image, defer noncritical JS; custom theme is viable candidate.
- https://shopify.dev/docs/storefronts/headless/overview and https://shopify.dev/docs/api/hydrogen/latest — headless Storefront API supports catalog, cart, checkout handoff; Hydrogen toolkit; mock.shop demo data before real store.
- https://github.com/shopify/hydrogen — official implementation repository, current README describes 2026-10+ toolkit; exact revision not inspected.
- https://shopify.dev/docs/storefronts/headless/legacy/hydrogen/fundamentals — Oxygen included on eligible paid plans including Basic; trial/dev environments require login.
- https://www.shopify.com/uk/pricing — Basic £25 monthly or £19/month billed yearly (£228 annual), advertised introductory offer subject to eligibility; card rates from 2%+25p. Domain/apps extra.
- https://shopify.dev/docs/api/checkout-ui-extensions/latest — information/shipping/payment UI extensions Plus-only; keep hosted checkout on Basic.
- https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices — smaller rendering buffer, batching, avoid synchronous GPU readbacks.
- https://web.dev/articles/vitals — good field thresholds p75 LCP <=2.5s, INP <=200ms, CLS <=0.1, mobile/desktop segmented.
## Candidate architecture (not selected)
Compare custom Liquid theme vs Hydrogen/Oxygen vs independent commerce. Recommend retain Shopify backend, prototype portable rendering module and compare theme/headless with identical scene. Fully independent commerce adds payment/order/security/fulfilment integration burden. Headless does not inherently improve GPU performance; verify supplier app compatibility, SEO, analytics/consent, cart persistence, checkout handoff and total cost.
## Proposed performance contract
Essential shopping HTML first; static poster then optional deferred single canvas; separate crisp UI; dynamic resolution and quality, pause offscreen/hidden, reduced-motion and WebGL failure fallback; no mandatory animation; preserve cart across worlds. Proposed frame targets 30fps mobile/60fps capable desktop, not measured. Compare static baseline, theme and headless with identical assets; real iOS Safari and low/mid Android, desktop, throttled network, cold/warm load, sustained thermal behavior, context loss and accessibility. Measure LCP/INP/CLS, bytes, frame times, memory and shopping task success. Field CWV cannot be established by lab tests alone.
## Next
T02 inspect official theme/Hydrogen source and real immersive storefront implementations; T03 rendering alternatives and prototype test plan; T04 supplier integrations and cost. No code, live store access, purchases or tests completed. Shared art review still open. Sources checked 2026-12-25; account eligibility not verified.
