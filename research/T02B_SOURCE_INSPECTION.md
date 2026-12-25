# T02B — Bounded source inspection
2026-12-25. Direct GitHub file reads, default branch at retrieval; blob SHA identifies exact inspected content, not a repository commit pin. No execution.
- Shopify/dawn layout/theme.liquid blob 43aeb6ddb6d5122d6279e0e39046652d8fbf9828: lines 52–63 deferred scripts; 342 content_for_layout; 355–358 cart routes. assets/global.js blob bde1d32efb702ad6bc28e9789497d619bc2ed898 lines 705–737 DeferredMedia poster/template activation. Supports HTML-first architecture, optional media.
- Shopify/hydrogen README.md blob 950472436d8a52807ef96e40f46df999e2d65ba5 lines 13–14 documents request handlers and HTML cart forms; line 97 documents standard events/actions and runtime scripts. README only, not verified runtime or supplier compatibility.
- mrdoob/three.js src/renderers/WebGLRenderer.js blob 868713fe5bafc82db4f2bcd22af88d777d95baff lines 103 WebGL1 unsupported since r163; 408–409 context listeners; 645–700 pixel ratio/size; 1097–1142 disposal and context loss/restoration. Candidate use: independent canvas, quality scaling, explicit disposal of owned resources and fallback on failure. Application-level recovery not automatic.
- brunosimon/folio-2025 package.json blob 3b1afa2840015e934ac4b04918464cebf8cb55c8 lines 13 ISC metadata, 36 three ^0.187.0. Package metadata only; actual scene lifecycle and asset licenses not yet inspected.
## Proposed tests
Compare full/75%/50% linear buffer scale: 1920x1080 -> 1440x810 -> 960x540; pixel counts 100%,56.25%,25%. Not measured speedup. Keep DOM crisp. Test single renderer, bounded frame loop, pause on hidden/offscreen, context loss, disposal, cart independence and static fallback. No architecture selection.
## Remaining
Need repository commit pins, deeper immersive scene and Hydrogen handler inspection, actual device tests and license review. T02B partial. No code or store changes. Latest shared art review outstanding.
