# SVG Rendering: Implementation Plan (Phase 7, Performance Investigations)

Phase 6 ended with a list of improvements that were proposed and not built (`SVG_DESIGN.md` sections 19.3, 19.4, 19.5, 21.6, and 21.7). The user asked on 28 November 2026 to investigate them, to decide for each one whether it is worth keeping, and to work in packages as in the earlier phases. This plan defines the packages and the rule for that decision.

## 1. Rule for Keeping a Change

A change is kept only when all of these hold:

1. **Same output.** The images that the test suite writes are byte for byte equal to those of the start commit, the conformance count stays at 1179 of 1618, and `results.tsv` stays equal line for line. No reference image, tolerance, expected failure, or expectation of an existing test changes.
2. **A measured gain.** At least one target cell is faster, or allocates less, with separated intervals, in alternating rounds against the start commit.
3. **No measured loss.** No other measured cell is slower with separated intervals. A core change also runs the non-SVG benchmarks.
4. **Bounded cost.** Memory that the change keeps alive has a stated bound, and a test shows the bound holds. A change that keeps pooled or unmanaged memory alive needs a defined point where it is released.

A change that fails rule 1 is not kept, also when it is faster: the package reports the gain and the largest channel difference, and the user decides later. A change that passes rule 1 but fails rule 2 is reverted: code without a measured gain is a cost.

The package decides by this rule and says for each attempt which condition decided it. The main session checks the decision in its review.

## 2. Rules for Every Package

The rules of `SVG_IMPLEMENTATION_PHASE6.md` section 2 apply, with these changes:

- **Measurement has a budget.** The user decided that long benchmark runs give no more valid data on this machine: the spread between processes is larger than the interval inside one process. A before and after claim uses 4 alternating rounds of 3 warmup and 5 measured iterations (`SVG_DESIGN.md` 21.1 and 19.5 give the reasons), on the target cells and a few control cells only. Extra rounds are for a cell that a decision depends on and that is not separated after 4 rounds. Each package has a wall-time budget for all its measurement, stated in its brief; when the budget is used, the package decides with what it has and says what was not measured. The full comparison matrix is not run again.
- **Public API.** Phase 6 allowed none. Phase 7 allows the one option that the user named: a way to turn the scene cache of package R1 off. Any other new public member is reported as a proposal, not added.
- **Defects of upstream code** (ImageSharp.Drawing core, ImageSharp, Fonts, PolygonClipper) are written as issue texts for the fork, not fixed, unless the fix is part of a target. A finding that lets small untrusted input cost much time or memory is marked "report privately".

## 3. Packages

The packages run one after the other, because each needs the machine alone for its measurements.

| Package | Content | Main targets |
|---|---|---|
| R1 | A scene cache inside `SvgDocument`, with an option to turn it off | Repeated draws of one document: TextHeavy, TextDecorations, Tiger, Icons |
| R2 | Layers, masks, and filters: mask effects in place, independent filtered elements in parallel, a pool for filter buffers above the pool limit of ImageSharp, the converted rows of a texture for replays | Dashboard, FilterShadows, FilterBlur, FilterChain |
| R3 | The blend of a partly covered row without the round trip through `Vector4`, and text: one fill per glyph run, a glyph coverage cache | One-thread rendering of every document; TextHeavy, TextDecorations |
| R4 | The load of custom properties: the computed style of an element reused by the box walks, cached substitutions | CssFeatures load |

### 3.1 R1: Scene Cache

`DrawingCanvas.CreateScene` and `RenderScene` already let a caller record a draw and replay it; a replay of TextHeavy takes 4.3 ms where a fresh render takes 10.1 ms (19.4). R1 gives the same to a caller that only calls `DrawSvg` or `SvgDocument.Render` again.

- **What to find out first:** what a retained scene depends on (target bounds, pixel format, configuration and backend, transform, graphics options, the clip and layer state of the canvas at the draw), so that the cache key is complete; whether a scene can be replayed into a canvas that already holds commands, inside a clip or a layer, and inside a canvas that is itself recorded into a scene; whether one scene can be replayed by several threads at once; what a scene holds (managed memory, pooled memory, images) and how much, per document and size.
- **Policy.** A document that is drawn once must not pay: the first draw with a key runs as today, and the cache starts with a later draw with the same key (the package measures whether "the second draw" or another rule is right). The cache has a bound on entries and on bytes per document, and evicts.
- **Lifetime.** `SvgDocument` is immutable and not disposable. A cached scene must not keep pooled or unmanaged memory alive without a release point (19.3: a retained scene holds pooled filter results). If no safe form exists for scenes with such resources, they are not cached, and the package says so.
- **Threads.** Concurrent draws of one document stay correct and do not block each other for long.
- **Option.** One `init` property on `SvgLoadOptions` turns the cache off. The package proposes the default with its measurements; the user named an option to disable, so the expected default is on.
- **Tests.** Cached and fresh draws give equal bytes for every feature document, pixel format, and placement that the existing retained scene test covers, and for draws inside a clip, a transform, a layer, and a recorded scene; concurrent draws; the bound and the eviction; the option; a document with filters and with patterns and images.

**Result (R1, 28 November 2026): kept** (`SVG_DESIGN.md` 22.1). The second draw of a document with the same state records a scene with managed memory only and keeps it (at most 4 scenes and 64 MB per document); later draws replay it. `SvgLoadOptions.CacheScenes` (default on) turns it off. Draws in a clip, a layer, or a region, on another backend, or with an allocator that has an accumulative limit or that ImageSharp does not provide, draw directly. Two core changes: internal recording hooks on `DrawingCanvas`, and one pass for a range with retained scenes and other work on the CPU backend. No pixel changed; the repeated draw at 1000 pixels is 24% (Tiger) to 91% (FilterShadows) faster with separated intervals, TextHeavy −41%, TextDecorations −39%; Icons is not separated (−4.8 ± 19.6%); the first draw, the single draw, and the non-SVG benchmarks show no separated change.

### 3.2 R2: Layers, Masks, and Filters

- **Mask effects in place.** Each mask band creates a new `Image` and a processor for its luminance effect (`ExecuteApplyItem`, 19.2, 19.5). Run the effect on the layer rows directly.
- **Filtered elements in parallel.** FilterShadows renders 96 small filter results one after the other on the calling thread (19.3). Independent filtered elements can render at the same time; the results must be drawn in document order.
- **Filter buffers above 4 MiB** come from outside the pool of ImageSharp and cost 8% to 16% per pixel through page faults and generation 2 collections (19.5). Try buffers per band, or a small cache of large blocks owned by the engine, with a release point.
- **Replay of filter results** converts the same texels to straight colors every time (19.3). Try a cached converted buffer per texture and opacity, with its memory stated.

**Result (R2, 28 November 2026): three targets kept, one not built** (`SVG_DESIGN.md` 22.2). Mask effects run on a pooled snapshot without an image and a processor, and the write-back of the image brush copies source pixels at full coverage under source composition in 8-bit formats (core changes; the Dashboard first draw allocates 61 to 64 KB less in every round, its time is not separated: −7.0 ± 22.9% and −17.3 ± 23.7%). Small filtered elements (at most 128K pixels per result) run at the same time before the walk, each on one thread, and the walk takes their results in document order (FilterShadows first draw −66.9 ± 3.0%, FilterChain −26.5 ± 16.8% with the default threads; one thread unchanged). Renderers of filter results keep converted rows from the second replay on, counted in the bound of the scene cache (the repeated draw of the three filter documents −30% to −39% in all six cells). A pool of filter buffers above 4 MiB was not built: the profile puts their cost at about 3% of FilterChain at 4000 pixels, and FilterBlur has nothing to reuse inside a draw. No pixel changed; tests 6758 passed, 155 skipped; conformance 1179; the controls and the non-SVG benchmarks show no separated change. Register entries D45 to D47.

### 3.3 R3: Blend and Text

- **The blend.** `PixelBlender<TPixel>` converts the destination row to `Vector4` and back for every partly covered span (19.1, 21.6). Find out whether an integer blend can give the bytes of the float path for `Rgba32` and normal source-over; rule 1 decides. If it cannot, report the gain and the largest channel difference of the best variant, and keep nothing.
- **Text.** Z4 analysed one fill per glyph run and a shared glyph geometry and built neither (19.4). First measure how often the conditions for equal bytes hold in the text documents (glyph pairs without a shared pixel, glyph instances with equal fractional positions); build only what the measurement supports.

**Result (R3, 28 November 2026): two targets kept, one not built** (`SVG_DESIGN.md` 22.3). The solid brush blends the partly covered pixels of an opaque color under normal source-over into `Rgba32` itself when the pixels under the piece are all opaque or transparent (one fused multiply-add per channel, or the color with the alpha of the coverage); an exhaustive and random comparison over 8.8 billion pixels found no byte that differs from the blender, while no integer blend was equal (the best differs in 0.0003% of the cases by one level). A scene kept by the scene cache stores the scan output of its fills of at most 128 x 128 pixels (at most 16 MB, counted in the bound of the cache; TextHeavy 1.7 MB at 1000 pixels), and its replays skip the scan of those fills. First draw −15% to −36% for Icons, StreetMap, TextHeavy, and Tiger (one thread), repeated draw of TextHeavy −67% to −86% and of TextDecorations −61% to −64%, all with separated intervals (3 rounds; target 3 alone −75% and −77%, 4 rounds). One fill per glyph run and shared glyph geometry were not built: the conditions hold for 69% of the glyphs of TextHeavy at 1000 pixels but the per-item work that a merge removes is about 8% of the samples, and equal fractions with the same band row occur for 3% of the glyphs. No pixel changed; tests 6765 passed, 155 skipped; conformance 1179; the controls and the non-SVG benchmarks show no separated loss. Register entries D48 and D49.

### 3.4 R4: Custom Properties

The computed style of an element is computed again for every box query of an ancestor (18.6), and each `var()` substitution draws from a budget (`SvgStyleContext.Budget`), so a cache changes which documents stay within the limit unless a cache hit charges the budget as a substitution does. Build the cache with that charge, so that every document that loads today loads with the same result and every document that fails today fails at the same point.

**Result (R4, 29 November 2026): two targets kept, two not built** (`SVG_DESIGN.md` 22.4). In a document with custom properties or `var()`, the resolve keeps the styles that the box queries compute for the descendants of a clipped element, under a key of the parent style, and the other query and the walk take them; a reused style charges the substitution budget with the characters of its computation and adds its math functions to the table again, so the limits apply at the same character and expression (tests at the limit, equal before and after). Paths of shapes with geometry from CSS and stroke boxes of shapes are kept under the same key. Everything is released when the resolve returns. The CssFeatures load −37.3 ± 5.6% (16.1 → 10.1 ms, 10.58 → 5.36 MB), its load and render at 1000 pixels on one thread −14.8 ± 7.9% (15.3 → 10.0 MB); the four control documents are not separated and allocate 8 bytes more per load. A cache per declaration was not built (4% of the substitutions repeat); a cache of the parse of substituted values (81% repeat) is a proposal. No pixel and no loaded value changed; tests 6774 passed, 155 skipped; conformance 1179. Register entries D50 and D51.

## 4. Hand-back Report

As in `SVG_IMPLEMENTATION_PHASE6.md` section 7. For each attempt: the hot spot, the change, the numbers before and after with intervals and allocation, whether the output stayed equal, and the keep or revert decision with the condition of section 1 that decided it. Then the wall time of the measurement stages against the budget. The package does not commit and does not push; the main session reviews, commits, and merges.

## 5. Follow-up Packages

Package R4 found two things in the SVG code that it did not change (`SVG_DESIGN.md` 22.4, "Found, not changed"). On 29 November 2026 the user asked to "fix both findings as follow-up packages". They run one after the other, R5 first, because R5 changes what some documents draw and R6 must not.

### 5.1 R5: `opacity: inherit` Under a Layer

A group whose opacity a layer applies (`isolation: isolate`, a mask, a blend mode, a coverage clip) gives its children a style with opacity 1 (`TryBeginComposite` in `SvgResolver.Compositing.cs`), so a child with `opacity: inherit` gets 1 instead of the computed opacity of its parent. CSS says that the inherited value is the computed value of the parent. This is a correctness fix, not a performance change, so the rule of section 1 does not apply: the output of a document that uses `opacity: inherit` under such a group changes to what CSS says, and no other output changes. The expectation of the new tests comes from the CSS rule and from the same document drawn without the layer, and is checked against Chromium as rendered output.

**Result (R5, 29 November 2026): fixed** (`SVG_DESIGN.md` 22.5). The resolve context carries the opacity that the element still applies (`SvgResolveContext.Opacity`) beside the computed style; a layer or a filter sets it to 1, and the children inherit from the computed style. The survey found the same defect in the content of a filter, fixed with it, and no other changed style that a descendant can inherit. The content of a layer keeps its style key; the content of a filter does not. 15 new test cases (14 documents compared with the literal value and the CSS alpha, and one `var()` document compared with literal values) fail on the start commit except the control without a layer, and pass after the fix; Chromium draws the same alpha in all 14. No test image changed (2,245 byte-equal, `results.tsv` equal), conformance 1179, tests 6,789 passed, 155 skipped; allocation per load equal within 0.5 KB. Register entries D52 and D53.

### 5.2 R6: The Style Cache for Every Document

Each clipped group asks for the boxes of all its descendants, so the box queries of nested clipped groups cost the number of shapes times the depth of the groups. The style cache of R4 (D50, D51) removes most of that cost, but only documents with custom properties have one. R6 gives every document the keys and the cache, created when a box query first keeps a style, so that a document without box queries of children pays nothing measurable. The rule of section 1 applies: equal output, a clear gain on a document of nested clipped groups, no separated loss on the load of the corpus documents, memory released when the resolve returns. Measurement budget: 30 minutes.

**Result (R6, 29 November 2026): kept** (`SVG_DESIGN.md` 22.6). Every document gives its styles keys; a document without custom properties creates the style cache at the first kept style of a box query and keeps only the keys of styles that substituted nothing (a first version that kept the styles cost the Dashboard load 72 KB more and was changed). The boxes of groups are kept per style key, viewport, and depth, and a kept box charges the substitution budget and the table of math functions as its computation did. The resolve of nested clipped groups no longer grows with the depth (plain document: 16 and 31 times faster at two depths in the stage profile; with custom properties 2.9 and 4.1 times); no corpus cell is slower with separated intervals; the Dashboard load allocates 21.8 KB more and CssFeatures 23.4 KB more, the other loads 8 bytes. Images byte-equal (2,245), `results.tsv` equal, conformance 1179, tests 6,793 passed, 155 skipped. Found, not changed: the render of shapes under nested clips grows with the depth times the shapes. Register entries D54 and D55. Measurement: 27 of 30 minutes.
