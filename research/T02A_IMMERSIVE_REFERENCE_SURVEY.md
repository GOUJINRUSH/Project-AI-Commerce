# T02A — Immersive reference survey

Public documentation reviewed 2026-12-25. Preliminary reference discovery, not full source audit or performance benchmark.

- https://bruno-simon.com/ and https://github.com/brunosimon/folio-2025/blob/main/sources/index.html : creator documents Three.js/TSL, WebGL/WebGPU, mobile controls and MIT source availability; server code withheld. Inspect exact revision and asset licences before reuse. Portfolio is not a shop.
- https://shopify.engineering/bfcm-3d-data-visualization : Shopify engineering 2020 case study describes Three.js prototypes and layered architecture. Candidate lesson: encapsulate environment layers. Not evidence of Shopify theme integration or current device performance.
- https://www.undreamstudio.com/projects/skybag-experience/ : studio documents April 2025 concept using WebGL, Three.js and Blender for scroll-based suitcase storytelling. No verified commerce or conversion metrics; do not copy scroll dependency.
- https://github.com/Shopify/dawn : official README describes server-rendered Liquid, progressive enhancement and HTML-first design. Main may contain unreleased features.
- https://github.com/Shopify/hydrogen : official README for 2026-10+ documents API client, caching, server cart handlers, HTML forms before JS, product/collection primitives. Older versions differ.

Proposed architecture: independent optional rendering module with layered scene components, semantic HTML shopping surface and static fallback; no platform selection. T02B must inspect pinned source files, renderer lifecycle, quality scaling, commerce integration and licences. No runtime tests, verified FPS, conversion evidence or implementation completed. Latest shared art review remains open.
