# SOCBB Metadata status updates

## 2026-W48/W49

_Reporting period_: 23 November 2026 – 6 December 2026

### Team Heck B.V.

- Releases: [v3.48.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.48.0), [v3.49.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.49.0)

- Added and revised feature entries:
  - Add `corner` CSS property (and friends) feature ([#4696](https://github.com/web-platform-dx/web-features/pull/4696))
  - `corner-shape`: revise description and group ([#4697](https://github.com/web-platform-dx/web-features/pull/4697))

- Backfilled compat keys:
  - `customized-built-in-elements`: backfill compat keys ([#4699](https://github.com/web-platform-dx/web-features/pull/4699))
  - `install`: backfill compat keys ([#4698](https://github.com/web-platform-dx/web-features/pull/4698))

- Infrastructure and tools:
  - `stats-graph.ts`: increase chart color contrast ([#4692](https://github.com/web-platform-dx/web-features/pull/4692))
  - Statistics: fix missing headings in generated reports ([#4693](https://github.com/web-platform-dx/web-features/pull/4693))

- Browser compat data:
  - Data guidelines: add mini style guide for notes ([#30762](https://github.com/mdn/browser-compat-data/pull/30762))
  - Chrome 158: more of `<install>` element shipped ([#31336](https://github.com/mdn/browser-compat-data/pull/31336))

- Notable reviews
  - Add `focus-without-user-activation` permissions policy feature ([#4679](https://github.com/web-platform-dx/web-features/pull/4679)) by @captainbrosset
  - Remove non-standard inline CSS keys from margin-trim ([#4691](https://github.com/web-platform-dx/web-features/pull/4691)) by @tunetheweb
  - Add CSS `ident()` function feature ([#4658](https://github.com/web-platform-dx/web-features/pull/4658)) by @nt1m
  - Add BigInt math feature ([#4711](https://github.com/web-platform-dx/web-features/pull/4711)) by @Elchi3
  - Updates for Chrome 158 release ([#31245](https://github.com/mdn/browser-compat-data/pull/31245)) by @Elchi3
  - Add BigInt Math methods ([#31274](https://github.com/mdn/browser-compat-data/pull/31274)) by @Elchi3
  - Remove list of constraints in getSupportedConstraints ([#31096](https://github.com/mdn/browser-compat-data/pull/31096)) by @Elchi3
  - Updates for Chrome 160 beta ([#31360](https://github.com/mdn/browser-compat-data/pull/31360)) by @Elchi3
  - Add overscroll areas (in Chrome behind a flag) ([#31349](https://github.com/mdn/browser-compat-data/pull/31349)) by @Elchi3
  - Add PerformanceEventTiming.targetSelector ([#31337](https://github.com/mdn/browser-compat-data/pull/31337)) by @Elchi3
  - Add Bluetooth features which are behind a flag in Chromiums ([#31334](https://github.com/mdn/browser-compat-data/pull/31334)) by @Elchi3

## 2026-W46/W47

_Reporting period_:  9 November 2026 – 22 November 2026

### Team Heck B.V.

- Releases: [v3.46.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.46.0), [v3.47.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.47.0)

- Added feature entries:
  - Add CSS navigation features (and navigation group) ([#4548](https://github.com/web-platform-dx/web-features/pull/4548))
  - Add `scroll-snap-type: pair` CSS feature ([#4522](https://github.com/web-platform-dx/web-features/pull/4522))
  - Add `polygon()` `round` keyword feature ([#4618](https://github.com/web-platform-dx/web-features/pull/4618))
  - Add `text-decoration-inset` CSS feature ([#4638](https://github.com/web-platform-dx/web-features/pull/4638))
  - Add `::field-content` CSS feature ([#4635](https://github.com/web-platform-dx/web-features/pull/4635))
  - Add WebAssembly wide arithmetic instructions feature ([#4654](https://github.com/web-platform-dx/web-features/pull/4654))
  - Add `flow-start` and `flow-end` CSS feature ([#4640](https://github.com/web-platform-dx/web-features/pull/4640))

- Backfilled compat keys:
  - `hsl`: backfill compat key ([#4619](https://github.com/web-platform-dx/web-features/pull/4619))
  - `filter`: backfill compat key ([#4620](https://github.com/web-platform-dx/web-features/pull/4620))
  - `masks`: backfill compat keys ([#4621](https://github.com/web-platform-dx/web-features/pull/4621))
  - `flexbox`: backfill compat keys ([#4622](https://github.com/web-platform-dx/web-features/pull/4622))
  - `grid`: backfill compat keys ([#4623](https://github.com/web-platform-dx/web-features/pull/4623))
  - `speech-recognition-grammar`: backfill compat key ([#4636](https://github.com/web-platform-dx/web-features/pull/4636))
  - `webtransport`: backfill compat keys ([#4637](https://github.com/web-platform-dx/web-features/pull/4637))
  - `background-blend-mode`: backfill compat keys ([#4639](https://github.com/web-platform-dx/web-features/pull/4639))
  - `document-isolation-policy`: backfill compat keys ([#4642](https://github.com/web-platform-dx/web-features/pull/4642))
  - `corner-shape`: backfill compat keys ([#4653](https://github.com/web-platform-dx/web-features/pull/4653))
  - `container-queries`: backfill compat keys ([#4665](https://github.com/web-platform-dx/web-features/pull/4665))
  - `mixin`: backfill compat keys ([#4676](https://github.com/web-platform-dx/web-features/pull/4676))
  - `overflow-overlay`: backfill compat keys ([#4677](https://github.com/web-platform-dx/web-features/pull/4677))
  - `writing-mode`: backfill compat keys ([#4678](https://github.com/web-platform-dx/web-features/pull/4678))

- Cleaned data:
  - Update privacy sandbox removal dates ([#4634](https://github.com/web-platform-dx/web-features/pull/4634))
  - Rename "Text wrap" group to "Text wrapping and hyphenation" ([#4662](https://github.com/web-platform-dx/web-features/pull/4662))

- mdn/browser-compat-data updates:
  - `position-visibility: anchor-{valid,visible}`: add Firefox Nightly support ([#31099](https://github.com/mdn/browser-compat-data/pull/31099))
  - `css.properties.pointer-events`: eliminate ranged values ([#31101](https://github.com/mdn/browser-compat-data/pull/31101))
  - `css.properties.pointer-events.bounding-box`: add Firefox impl URL ([#31102](https://github.com/mdn/browser-compat-data/pull/31102))
  - Fix `experimental` values ([#31106](https://github.com/mdn/browser-compat-data/pull/31106))
  - Mark `overflow` `overlay` values as deprecated ([#31103](https://github.com/mdn/browser-compat-data/pull/31103))
  - Protected Audience APIs: Chrome 157 removes most but not all ([#31120](https://github.com/mdn/browser-compat-data/pull/31120))
  - `css.properties.writing-mode`: add vertically-oriented table cells subfeature ([#31145](https://github.com/mdn/browser-compat-data/pull/31145))
  - `contextmenu` event: add behavioral subfeature for popover light dismiss ([#31144](https://github.com/mdn/browser-compat-data/pull/31144))
  - Mark `overflow` `overlay` values as deprecated, consistently ([#31203](https://github.com/mdn/browser-compat-data/pull/31203))

- Infrastructure and tools:
  - `audit-consumers.ts`: match revised Chromium use counter names ([#4480](https://github.com/web-platform-dx/web-features/pull/4480))
  - caniuse mappings: add helpful error message for `wf-` IDs ([#4345](https://github.com/web-platform-dx/web-features/pull/4345))
  - Statistics: add script to generate coverage gap graphs ([#4624](https://github.com/web-platform-dx/web-features/pull/4624))
  - Statistics: schedule coverage gap graphs ([#4625](https://github.com/web-platform-dx/web-features/pull/4625))

- Notable reviews:
  - Add `wrap-inside` CSS property feature ([#4647](https://github.com/web-platform-dx/web-features/pull/4647)) by @nt1m
  - Add `random-item()` CSS function feature ([#4646](https://github.com/web-platform-dx/web-features/pull/4646)) by @nt1m
  - Add `white-space-trim` CSS property feature ([#4648](https://github.com/web-platform-dx/web-features/pull/4648)) by @nt1m
  - Add `hyphenate-limit-lines` CSS property feature ([#4649](https://github.com/web-platform-dx/web-features/pull/4649)) by @nt1m
  - Updates for Safari 27.3 beta ([#31050](https://github.com/mdn/browser-compat-data/pull/31050)) by @Elchi3
  - Add Document-Isolation-Policy subfeatures ([#31061](https://github.com/mdn/browser-compat-data/pull/31061)) by @Elchi3
  - Safari 27.2 supports CSS fit-tolerance ([#31025](https://github.com/mdn/browser-compat-data/pull/31025)) by @Elchi3
  - Updates for Safari TP 255 ([#31024](https://github.com/mdn/browser-compat-data/pull/31024)) by @Elchi3
  - Updates for Safari 27.1 ([#31048](https://github.com/mdn/browser-compat-data/pull/31048)) by @Elchi3
  - Rename nested `@page` at-rules ([#30953](https://github.com/mdn/browser-compat-data/pull/30953)) by @Elchi3
  - [Google Privacy Sandbox] Chrome 156 stubs out Fenced Frame API ([#31038](https://github.com/mdn/browser-compat-data/pull/31038)) by @Elchi3
  - Chrome & Firefox don't support historical-forms at-rule ([#30954](https://github.com/mdn/browser-compat-data/pull/30954)) by @Elchi3
  - Add NV_shader_noperspective_interpolation WebGL extension ([#30977](https://github.com/mdn/browser-compat-data/pull/30977)) by @Elchi3
  - Add EXT_conservative_depth WebGL extension ([#31017](https://github.com/mdn/browser-compat-data/pull/31017)) by @Elchi3
  - Add EXT_render_snorm WebGL extension ([#31015](https://github.com/mdn/browser-compat-data/pull/31015)) by @Elchi3
  - Add OES_sample_variables WebGL extension ([#31014](https://github.com/mdn/browser-compat-data/pull/31014)) by @Elchi3
  - Add OES_shader_multisample_interpolation WebGL extension ([#31013](https://github.com/mdn/browser-compat-data/pull/31013)) by @Elchi3
  - Add WEBGL_polygon_mode WebGL extension ([#30996](https://github.com/mdn/browser-compat-data/pull/30996)) by @Elchi3
  - Add WEBGL_render_shared_exponent WebGL extension ([#30988](https://github.com/mdn/browser-compat-data/pull/30988)) by @Elchi3
  - Add WEBGL_stencil_texturing WebGL extension ([#30982](https://github.com/mdn/browser-compat-data/pull/30982)) by @Elchi3
  - Updates for Safari TP 256 ([#31058](https://github.com/mdn/browser-compat-data/pull/31058)) by @Elchi3
  - Add EXT_depth_clamp WebGL extension ([#31016](https://github.com/mdn/browser-compat-data/pull/31016)) by @Elchi3
  - Split out overlay value in CSS overflow properties ([#31138](https://github.com/mdn/browser-compat-data/pull/31138)) by @Elchi3
  - Add CSS mixins ([#31174](https://github.com/mdn/browser-compat-data/pull/31174)) by @Elchi3
  - Add flow-start/flow-end values to CSS alignment properties ([#31019](https://github.com/mdn/browser-compat-data/pull/31019)) by @Elchi3

## 2026-W44/W45

_Reporting period_: 26 October 2026 – 8 November 2026

### Team Heck B.V.

- Releases: [v3.45.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.45.0)

- Added feature entries:
  - Add `resizable` media query feature ([#4579](https://github.com/web-platform-dx/web-features/pull/4579))
  - Add window resizing feature ([#4571](https://github.com/web-platform-dx/web-features/pull/4571))
  - Add `display-state` media query feature ([#4578](https://github.com/web-platform-dx/web-features/pull/4578))
  - Add `window-management` group ([#4599](https://github.com/web-platform-dx/web-features/pull/4599))

- Backfilled compat keys:
  - `wasm-multi-memory`: backfill compat keys ([#4570](https://github.com/web-platform-dx/web-features/pull/4570))
  - `flexbox`: backfill compat keys ([#4569](https://github.com/web-platform-dx/web-features/pull/4569))
  - `focusgroup`: backfill compat keys ([#4581](https://github.com/web-platform-dx/web-features/pull/4581))
  - `grid`: backfill compat keys ([#4585](https://github.com/web-platform-dx/web-features/pull/4585))
  - `gap-decorations`: backfill compat keys ([#4584](https://github.com/web-platform-dx/web-features/pull/4584))
  - `focusgroup`: backfill compat keys ([#4590](https://github.com/web-platform-dx/web-features/pull/4590))
  - `interest-invokers`: backfill compat keys ([#4589](https://github.com/web-platform-dx/web-features/pull/4589))
  - `svg`: backfill compat keys ([#4594](https://github.com/web-platform-dx/web-features/pull/4594))
  - `wasm-typed-fun-refs`: backfill compat keys ([#4593](https://github.com/web-platform-dx/web-features/pull/4593))
  - `wasm-garbage-collection`: backfill compat keys ([#4592](https://github.com/web-platform-dx/web-features/pull/4592))
  - `wasm-reference-types`: backfill compat keys ([#4591](https://github.com/web-platform-dx/web-features/pull/4591))
  - `html-setters` and `html-streaming-setters`: backfill compat keys ([#4583](https://github.com/web-platform-dx/web-features/pull/4583))
  - `notifications`: backfill compat key ([#4582](https://github.com/web-platform-dx/web-features/pull/4582))
  - `webgpu`: backfill compat keys ([#4580](https://github.com/web-platform-dx/web-features/pull/4580))
  - `flexbox`: backfill compat keys ([#4586](https://github.com/web-platform-dx/web-features/pull/4586))
  - `random-function`: backfill compat keys ([#4572](https://github.com/web-platform-dx/web-features/pull/4572))
  - `web-audio`: backfill compat key ([#4605](https://github.com/web-platform-dx/web-features/pull/4605))
  - `speech-recognition`: backfill compat keys ([#4606](https://github.com/web-platform-dx/web-features/pull/4606))
  - `scoped-custom-element-registries`: backfill compat key ([#4609](https://github.com/web-platform-dx/web-features/pull/4609))
  - `offline-audio-context-incremental-rendering`: backfill compat keys ([#4603](https://github.com/web-platform-dx/web-features/pull/4603))

- Infrastructure and tools:
  - `next` releases: create a new release if the draft release is missing ([#4597](https://github.com/web-platform-dx/web-features/pull/4597))
  - `next` releases: fix shell quoting bug ([#4598](https://github.com/web-platform-dx/web-features/pull/4598))

- Notable reviews:
  - `container-scroll-state-queries`: include `scrolled` key ([#4567](https://github.com/web-platform-dx/web-features/pull/4567)) by @rviscomi
  - `canvas-html`: update name, description, and expected compat keys ([#4560](https://github.com/web-platform-dx/web-features/pull/4560)) by @ewewraw
  - Add Document-Isolation-Policy feature ([#4561](https://github.com/web-platform-dx/web-features/pull/4561)) by @adamsilverstein
  - Add OfflineAudioContext incremental rendering feature ([#4475](https://github.com/web-platform-dx/web-features/pull/4475)) by @Rutujakirad

## 2026-W42/W43

_Reporting period_: 12 October 2026 – 25 October 2026

### Team Heck B.V.

- Releases: [v3.43.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.43.0), [v3.44.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.44.0)

- Added feature entries
  - Break out `AccentColor` and `AccentColorText` from `system-color` CSS feature ([#4503](https://github.com/web-platform-dx/web-features/pull/4503))
  - Add `revert-rule` feature ([#4534](https://github.com/web-platform-dx/web-features/pull/4534))
  - Add `column-wrap` feature ([#4521](https://github.com/web-platform-dx/web-features/pull/4521))

- Backfilled compat keys
  - `currentcolor`: backfill CSS type compat key ([#4502](https://github.com/web-platform-dx/web-features/pull/4502))
  - `transforms3d`: backfill compat keys ([#4501](https://github.com/web-platform-dx/web-features/pull/4501))
  - `textarea`: backfill `wrap` attribute compat keys ([#4500](https://github.com/web-platform-dx/web-features/pull/4500))
  - `draganddrop`: backfill `draggable` attribute compat key ([#4499](https://github.com/web-platform-dx/web-features/pull/4499))
  - `borders`: backfill `<line-width>` CSS type compat key ([#4497](https://github.com/web-platform-dx/web-features/pull/4497))
  - `animations-css`: backfill compat keys ([#4496](https://github.com/web-platform-dx/web-features/pull/4496))
  - `svg`: backfill compat keys ([#4495](https://github.com/web-platform-dx/web-features/pull/4495))
  - `mouse-events`: backfill compat keys ([#4494](https://github.com/web-platform-dx/web-features/pull/4494))
  - `arianotify`: backfill compat key ([#4493](https://github.com/web-platform-dx/web-features/pull/4493))
  - `color`: backfill `currentcolor` compat key ([#4410](https://github.com/web-platform-dx/web-features/pull/4410))
  - `flexbox`: backfill compat keys ([#4492](https://github.com/web-platform-dx/web-features/pull/4492))
  - `wasm-non-trapping-float-to-int`: backfill compat keys ([#4510](https://github.com/web-platform-dx/web-features/pull/4510))
  - `wasm-bulk-memory`: backfill compat keys ([#4518](https://github.com/web-platform-dx/web-features/pull/4518))
  - `webnn`: backfill compat keys ([#4519](https://github.com/web-platform-dx/web-features/pull/4519))
  - `intl`: backfill compat keys ([#4514](https://github.com/web-platform-dx/web-features/pull/4514))
  - `trusted-types`: backfill compat keys ([#4517](https://github.com/web-platform-dx/web-features/pull/4517))
  - `media-capture`: backfill compat keys ([#4520](https://github.com/web-platform-dx/web-features/pull/4520))
  - `masks`: backfill compat keys ([#4516](https://github.com/web-platform-dx/web-features/pull/4516))
  - `mask-border`: backfill compat keys ([#4515](https://github.com/web-platform-dx/web-features/pull/4515))
  - `font-variant-ligatures`: backfill compat keys ([#4512](https://github.com/web-platform-dx/web-features/pull/4512))
  - `font-variant-east-asian`: backfill compat keys ([#4511](https://github.com/web-platform-dx/web-features/pull/4511))
  - `font-variant-numeric`: backfill compat keys ([#4513](https://github.com/web-platform-dx/web-features/pull/4513))
  - `source`: backfill compat keys ([#4413](https://github.com/web-platform-dx/web-features/pull/4413))
  - `scroll-triggered-animations`: add `api.AnimationTrigger` compat key ([#4524](https://github.com/web-platform-dx/web-features/pull/4524))
  - `show-picker-input`: backfill compat keys ([#4542](https://github.com/web-platform-dx/web-features/pull/4542))
  - `font-variant-caps`: backfill compat keys ([#4543](https://github.com/web-platform-dx/web-features/pull/4543))
  - `fedcm`: backfill compat keys ([#4544](https://github.com/web-platform-dx/web-features/pull/4544))
  - `clear-site-data`: backfill compat keys ([#4545](https://github.com/web-platform-dx/web-features/pull/4545))
  - `flexbox`: backfill compat keys ([#4546](https://github.com/web-platform-dx/web-features/pull/4546))
  - `svg`: backfill compat keys ([#4547](https://github.com/web-platform-dx/web-features/pull/4547))
  - `local-network-access`: backfill compat keys ([#4535](https://github.com/web-platform-dx/web-features/pull/4535))

- Infrastructure and tools
  - Dependabot: remove `caniuse-lite` from cooldown exemption ([#4523](https://github.com/web-platform-dx/web-features/pull/4523))
  - Statistics workflow: add monthly report ([#4554](https://github.com/web-platform-dx/web-features/pull/4554))

- Notable reviews:
  - Add scroll triggered animations feature ([#4163](https://github.com/web-platform-dx/web-features/pull/4163)) by @captainbrosset
  - HTML setters remove erroneous shadowdom methods ([#4529](https://github.com/web-platform-dx/web-features/pull/4529)) by @tunetheweb
  - Remove runScripts and sanitizer from TrustedHTMLParserOptions ([#4550](https://github.com/web-platform-dx/web-features/pull/4550)) by @tunetheweb
  - Add dir global attribute feature ([#4533](https://github.com/web-platform-dx/web-features/pull/4533)) by @xfq

## 2026-W40/W41

_Reporting period_: 28 September 2026 – 11 October 2026

### Team Heck B.V.

- Releases: [v3.40.1](https://github.com/web-platform-dx/web-features/releases/tag/v3.40.1), [v3.41.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.41.0), [v3.42.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.42.0), [browser-compat-data@v8.1.4](https://github.com/mdn/browser-compat-data/releases/tag/v8.1.4)

- Notable reviews
  - Remove HTML setters DocumentType APIs ([#4449](https://github.com/web-platform-dx/web-features/pull/4449)) by @tunetheweb
  - Remove HTML setters DocumentType APIs ([mdn/browser-compat-data#30701](https://github.com/mdn/browser-compat-data/pull/30701)) by @tunetheweb
  - Update label usage guidance ([mdn/browser-compat-data#30553](https://github.com/mdn/browser-compat-data/pull/30553)) by @caugner
  - Restructure CSS properties which contain contexts (mdn/browser-compat-data#30613](https://github.com/mdn/browser-compat-data/pull/30613)) by @Elchi3
  - Data for svg.elements.textPath.method ([mdn/browser-compat-data#30677](https://github.com/mdn/browser-compat-data/pull/30677)) by @Josh-Cena

- Schema
  - Allow overlapping compat keys ([#4034](https://github.com/web-platform-dx/web-features/pull/4034))

- Infrastructure and tools
  - Switch from `fdir` to Node.js `fs` globbing builtin ([#4472](https://github.com/web-platform-dx/web-features/pull/4472), [#4489](https://github.com/web-platform-dx/web-features/pull/4489))

- Statistics generation
  - `stats-report.ts`: add header and footer options ([#4454](https://github.com/web-platform-dx/web-features/pull/4454))

- Added features
  - Add `scroll-axis-lock` feature ([#4455](https://github.com/web-platform-dx/web-features/pull/4455))
  - Add wheel events momentum feature ([#4448](https://github.com/web-platform-dx/web-features/pull/4448))
  - Add `text-decoration-skip-spaces` feature ([#4406](https://github.com/web-platform-dx/web-features/pull/4406))
  - Add iterator `includes()` method feature ([#4405](https://github.com/web-platform-dx/web-features/pull/4405))
  - Add feature for joint iteration (`Iterator.zip()` and `Iterator.zipKeyed()`) ([#4404](https://github.com/web-platform-dx/web-features/pull/4404))
  - Add `substr()` string method feature (discouraged) ([#4393](https://github.com/web-platform-dx/web-features/pull/4393))
  - Add `CSSPseudoElement` feature ([#4450](https://github.com/web-platform-dx/web-features/pull/4450))
  - Add a feature for the `X-Frame-Options` header ([#4441](https://github.com/web-platform-dx/web-features/pull/4441))
  - Add feature for animation event animation accessors ([#4444](https://github.com/web-platform-dx/web-features/pull/4444))
  - Add retriable module loading feature ([#4387](https://github.com/web-platform-dx/web-features/pull/4387))

- Feature data updates:
  - `display-contents`: reinstate compat keys and unfreeze status ([#4388](https://github.com/web-platform-dx/web-features/pull/4388))
  - `subresource-integrity`: fix description typo ([#4481](https://github.com/web-platform-dx/web-features/pull/4481))
  - Add retriable module loading keys ([mdn/browser-compat-data#30604](https://github.com/mdn/browser-compat-data/pull/30604))
  - `html.elements.img.sizes.auto`: set Safari as partial due to SVG bug ([mdn/browser-compat-data#30663](https://github.com/mdn/browser-compat-data/pull/30663))
  - Clean up `AccentColor` and `AccentColorText` data ([mdn/browser-compat-data#30637](https://github.com/mdn/browser-compat-data/pull/30637))
  - Add subfeatures for `api.Element.pseudo` parameter values ([mdn/browser-compat-data#30700](https://github.com/mdn/browser-compat-data/pull/30700))
  - `html.elements.progress`: drop needless Firefox notes ([mdn/browser-compat-data#30802](https://github.com/mdn/browser-compat-data/pull/30802))
  - `html.elements.progress`: iOS renders indeterminate progress bars ([mdn/browser-compat-data#30801](https://github.com/mdn/browser-compat-data/pull/30801))

- Backfilled compat keys
  - `http11`: backfill `Upgrade` header compat key ([#4434](https://github.com/web-platform-dx/web-features/pull/4434))
  - `input`: backfill compat key ([#4435](https://github.com/web-platform-dx/web-features/pull/4435))
  - `multi-column`: backfill `auto` value compat key ([#4436](https://github.com/web-platform-dx/web-features/pull/4436))
  - `postmessage`: backfill compat key ([#4437](https://github.com/web-platform-dx/web-features/pull/4437))
  - `border-image`: backfill `border-image-source: none` compat key ([#4438](https://github.com/web-platform-dx/web-features/pull/4438))
  - `selection-api`: backfill `offset_parameter_optional` compat keys ([#4440](https://github.com/web-platform-dx/web-features/pull/4440))
  - `svg`: backfill compat key ([#4442](https://github.com/web-platform-dx/web-features/pull/4442))

## 2026-W38/W39

_Reporting period_: 14 September 2026 – 27 September 2026

### Team Heck B.V.

- Released [v3.39.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.39.0), [v3.40.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.40.0)
- Infrastructure and tools:
  - Switch from Mocha to `node:test` test runner ([#4364](https://github.com/web-platform-dx/web-features/pull/4364))
  - Switch from c8 to Node's built-in coverage reporter ([#4390](https://github.com/web-platform-dx/web-features/pull/4390))
- Statistics generation:
  - `stats.ts`: add commit hash and timestamp to output ([#4346](https://github.com/web-platform-dx/web-features/pull/4346))
  - Statistics: generate a markdown report from `stats.ts` ([#4294](https://github.com/web-platform-dx/web-features/pull/4294))
  - Statistics: add GitHub Actions workflow ([#4295](https://github.com/web-platform-dx/web-features/pull/4295))
  - `stats-report.ts`: improve date and commit range formatting ([#4395](https://github.com/web-platform-dx/web-features/pull/4395))
  - `stats-report.ts`: fix typo in comparison URL ([#4401](https://github.com/web-platform-dx/web-features/pull/4401))
  - Statistics: post stats weekly ([#4396](https://github.com/web-platform-dx/web-features/pull/4396))
  - `stats-report.ts`: fix incorrect change in total caniuse IDs ([#4419](https://github.com/web-platform-dx/web-features/pull/4419))
- Added and revised feature entries
  - Revise performance timing entries' names and descriptions ([#4278](https://github.com/web-platform-dx/web-features/pull/4278))
  - Add `initialPermissionStatus` discouraged feature ([#4365](https://github.com/web-platform-dx/web-features/pull/4365))
  - `import-defer`: include `import.defer()` as part of this feature ([#4385](https://github.com/web-platform-dx/web-features/pull/4385))
  - Add `named-feature()` feature ([#4272](https://github.com/web-platform-dx/web-features/pull/4272))
  - `uint8array-base64-hex`: revise description ([#4254](https://github.com/web-platform-dx/web-features/pull/4254))
  - Add discouraged feature for `trimLeft()` and `trimRight()` ([#4386](https://github.com/web-platform-dx/web-features/pull/4386))
  - Disambiguate container size queries feature ([#4310](https://github.com/web-platform-dx/web-features/pull/4310))
  - Add name-only container queries feature ([#4311](https://github.com/web-platform-dx/web-features/pull/4311))
  - `symbols()` CSS function: revise ID and description ([#4400](https://github.com/web-platform-dx/web-features/pull/4400))
  - Add gamut mapping feature ([#4392](https://github.com/web-platform-dx/web-features/pull/4392))
  - Add feature for `Iterator.prototype.join()` ([#4403](https://github.com/web-platform-dx/web-features/pull/4403))
- Grouped feature entries
  - Add an `anchor-positioning` group ([#4313](https://github.com/web-platform-dx/web-features/pull/4313))
  - Group more CSS text features ([#4407](https://github.com/web-platform-dx/web-features/pull/4407))
- Backfilled compat keys:
  - `select`: add `HTMLOptionsCollection` compat keys ([#4367](https://github.com/web-platform-dx/web-features/pull/4367))
  - `outline`: assign `auto` value compat key ([#4408](https://github.com/web-platform-dx/web-features/pull/4408))
  - `background-position`: backfill compat keys ([#4414](https://github.com/web-platform-dx/web-features/pull/4414))
  - `clip-path`: backfill `none` value compat key ([#4416](https://github.com/web-platform-dx/web-features/pull/4416))
  - `font-size`: backfill keyword values compat keys ([#4417](https://github.com/web-platform-dx/web-features/pull/4417))
  - `text-shadow`: backfill `none` value compat key ([#4409](https://github.com/web-platform-dx/web-features/pull/4409))
  - `pointer-events`: backfill compat keys ([#4411](https://github.com/web-platform-dx/web-features/pull/4411))
  - `svg`: backfill compat keys ([#4412](https://github.com/web-platform-dx/web-features/pull/4412))
- Browser compat data:
  - `api.HTMLGeolocationElement.initialPermissionStatus`: mark as deprecated ([#30519](https://github.com/mdn/browser-compat-data/pull/30519))
  - `javascript.builtins.String.trimStart` and `trimEnd`: break out `trim{Left,Right}` ([#30520](https://github.com/mdn/browser-compat-data/pull/30520))
  - Unmark `css.selectors.-webkit-meter-bar` as deprecated ([#30610](https://github.com/mdn/browser-compat-data/pull/30610))
  - `api.MouseEvent.layer{X,Y}`: add spec URLs and mark as standard ([#30651](https://github.com/mdn/browser-compat-data/pull/30651))
  - Add guideline for handling A/B tests and feature rollouts ([#30486](https://github.com/mdn/browser-compat-data/pull/30486))
- Noteworthy reviews:
  - Add feature for extended-lifetime shared workers ([#4341](https://github.com/web-platform-dx/web-features/pull/4341)) by @jgraham
  - Add caniuse links where the IDs are different ([#3301](https://github.com/web-platform-dx/web-features/pull/3301)) by @foolip
  - Split out type=week|month input types from input-date-time ([#4371](https://github.com/web-platform-dx/web-features/pull/4371)) by @jgraham
  - Update webdriver-bidi with the new BCD keys ([#2777](https://github.com/web-platform-dx/web-features/pull/2777)) by @captainbrosset
  - Add HTML setters features ([#4318](https://github.com/web-platform-dx/web-features/pull/4318)) by @tunetheweb
  - Make CSS animatable data consistent (https://github.com/mdn/browser-compat-data/pull/30417) by @chrisdavidmills
  - Remove partial_implementation from ariaNotify() for Chromium ([#30571](https://github.com/mdn/browser-compat-data/pull/30571)) by @captainbrosset
  - fix(lint): apply link replacements at exact offsets ([#30657](https://github.com/mdn/browser-compat-data/pull/30657)) by @caugner

## 2026-W36/W37

_Reporting period_: 31 August 2026 – 13 September 2026

### Team Heck B.V.

- Releases: [v3.36.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.36.0), [v3.37.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.37.0), [v3.38.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.38.0)
- Added responsive iframes feature ([#4077](https://github.com/web-platform-dx/web-features/pull/4077))
- Reviewed `<template for>` (out of order patching) feature ([#4265](https://github.com/web-platform-dx/web-features/pull/4265))
- Added anchor positioning animations and transitions feature ([#4270](https://github.com/web-platform-dx/web-features/pull/4270))
- Added `window-drag` feature ([#4273](https://github.com/web-platform-dx/web-features/pull/4273))
- Added `flex-wrap: balance` feature ([#4274](https://github.com/web-platform-dx/web-features/pull/4274))
- Added `alpha()` CSS function feature ([#4275](https://github.com/web-platform-dx/web-features/pull/4275))
- Marked `xslt` as discouraged ([#4271](https://github.com/web-platform-dx/web-features/pull/4271))
- Fixed bugs and did table setting for statistics generation ([#4281](https://github.com/web-platform-dx/web-features/pull/4281), [#4289](https://github.com/web-platform-dx/web-features/pull/4289), [#4290](https://github.com/web-platform-dx/web-features/pull/4290), [#4291](https://github.com/web-platform-dx/web-features/pull/4291), [#4291](https://github.com/web-platform-dx/web-features/pull/4291))
- Filed ten issues to create new feature entries for things not yet tracked, but where certain data consumers (see [#4287](https://github.com/web-platform-dx/web-features/issues/4287 "web-features consumers report for 2026-09-01")) are expecting them to exist already ([#4302](https://github.com/web-platform-dx/web-features/issues/4302 "Iterator Includes"), [#4303](https://github.com/web-platform-dx/web-features/issues/4303 "Import Bytes (Bytes Modules)"), [#4304](https://github.com/web-platform-dx/web-features/issues/4304 "Iterator Join"), [#4305](https://github.com/web-platform-dx/web-features/issues/4305 "`initialPermissionStatus` (discouraged feature)"), [#4306](https://github.com/web-platform-dx/web-features/issues/4306 "`CSSPseudoElement`"), [#4307](https://github.com/web-platform-dx/web-features/issues/4307 "`path-length` CSS property"), [#4308](https://github.com/web-platform-dx/web-features/issues/4308 "`Iterator.zip()` and `zipKeyed()` (joint iteration)"), [#4309](https://github.com/web-platform-dx/web-features/issues/4309 "Web Haptics (API)"), [#4324](https://github.com/web-platform-dx/web-features/issues/4324 "`trimLeft` and `trimRight` (discouraged)"), [#4325](https://github.com/web-platform-dx/web-features/issues/4325 "`substr()` string method (discouraged)")).
- Added `import defer` JavaScript proposal data ([mdn/browser-compat-data#30425](https://github.com/mdn/browser-compat-data/pull/30425))
- Unblocked `attr()`'s status block on `<url>` type ([#4334](https://github.com/web-platform-dx/web-features/pull/4334))
- Added `container-anchor-position-queries` to `container-queries` group ([#4312](https://github.com/web-platform-dx/web-features/pull/4312))

## 2026-W34/35

_Reporting period_: 17 August 2026 – 28 August 2026

### Team Heck B.V.

- Releases: [web-features@v3.35.0](https://github.com/web-platform-dx/web-features/releases/tag/v3.35.0), [web-features@v3.35.1](https://github.com/web-platform-dx/web-features/releases/tag/v3.35.1)
- Updated stats script ([#4030](https://github.com/web-platform-dx/web-features/pull/4030 "web-platform-dx/web-features#4030"))
- `fencedframe`: marked privacy sandbox as discouraged, pending removal ([#4260](https://github.com/web-platform-dx/web-features/pull/4260 "web-platform-dx/web-features#4260"))
- Added stats to release artifacts ([#4264](https://github.com/web-platform-dx/web-features/pull/4264 "web-platform-dx/web-features#4264"))
- Discovered and fixed a bug in the BCD release notes with Florian ([mdn/browser-compat-data#30299](https://github.com/mdn/browser-compat-data/pull/30299 "Exclude &quot;next&quot; tags in release notes script"), [mdn/browser-compat-data#30298](https://github.com/mdn/browser-compat-data/pull/30298 "Don&#x27;t use `next` as basis for generating regular releases"))

## 2026-W32/33

_Reporting period_: 3 August 2026 – 14 August 2026

### Team Heck B.V.

- Releases: [web-features@v3.34.3](https://github.com/web-platform-dx/web-features/releases/tag/v3.34.3)
- Added a discouraged `anchors-valid` and `anchors-visible` feature ([#4227](https://github.com/web-platform-dx/web-features/pull/4227 "web-platform-dx/web-features#4227"))
