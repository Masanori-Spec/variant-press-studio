# VariantPress Studio — v1.0.0

[日本語](README.ja.md) · [MIT License](LICENSE) · [Successful Chromium CI](https://github.com/Masanori-Spec/variant-press-studio/actions/runs/52273204244)

**Creative production, review and release in one local workspace.** An offline, single-person static image studio for small teams, game promotion and independent creators. Take a campaign through records, localized copy, reusable size-specific templates, preview/QA, review and a verifiable export. **v1.0.0 first formal release.** The complete browser acceptance suite passed on official Chromium 151 in [CI run 52273204244](https://github.com/Masanori-Spec/variant-press-studio/actions/runs/52273204244). All application runtime, CSS, synthetic fixtures, and acceptance test bytes are identical to the successful development package. The formal distribution adds version metadata, result evidence and package integrity checks; its own distribution CI is prepared for rerun.

![Independent native synthetic output samples, not UI screenshots](interop-contact-sheet.png)

The 12 pictured graphics were generated from the studio's normal SVG export plan and independently rasterized using Inkscape 1.4, not the production Chromium Canvas route.

Runtime/test byte comparison (ZIP: `VariantPressStudio/docs/evidence/formal-runtime-match.json`).

## Start locally

[Download v1.0.0 source ZIP](VariantPressStudio-v1.0.0.zip) · [SHA-256 checksum](VariantPressStudio-v1.0.0.zip.sha256). Compare the archive hash, then extract and run the following command inside the VariantPressStudio directory. A complete source checkout works too. The ZIP includes RELEASE-MANIFEST.sha256 for member integrity (not a digital signature).

No package installation, cloud account, service or API fee is required for the app. It is a static ES-module browser application. Python 3.10+ starts a localhost-only file server; a supported preinstalled modern Chromium browser is needed for the UI. Do not open index.html using file:// because modules, WebCrypto and database origin semantics require a proper secure local origin.

~~~
python3 tools/serve.py --port 8735
~~~

Open http://127.0.0.1:8735/ in an existing browser. The server binds only 127.0.0.1. The app's first project is an original synthetic exhibition demonstration. Japanese and English interface switch is in the header. All work stays in the browser's IndexedDB and downloadable local files. External resources and network services are not used.

## Scenario: LUMEN campaign

1. Open Content. The demo uses two cards, JA/EN, and three sizes (square, portrait, wide): 12 expected variants. The second card intentionally includes a long Japanese description and missing English image. Use Review to inspect preview, exact dependency fingerprint, and blockers.
2. Content → Load demo repair CSV → inspect staged changes → Apply. This replaces the long description and binds the missing local image without guessing absent language data. Or edit the language fields manually. Import ordinary static PNG/JPEG under explicit ID; the converter stores decoded canonical PNG.
3. Templates → select a size → Start draft. Add/reorder/remove rectangles, text boxes, images; choose literal/field bindings; edit x, y, width, height, font, fit and paint. Drag the selected frame or focus the canvas and use arrow keys (Shift=10px); numeric fields are an accessible alternative. Use Undo/Redo within the current editing session. Copy another size's layout with scaled bounds if desired. Commit a named version or discard draft; prior committed layouts remain. Activation can restore a previous version.
4. Review. A variant with blocking QA cannot be approved, and a pending draft blocks review/release for that template. For each visual preview, check typography and any heuristic warnings. Approve current dependency fingerprint, or request changes with note. A specific Japanese/English copy edit changes only the variants referencing that field in that language. Name/unused field changes keep approvals. A layout edit for the wide size changes only the wide variants.
5. Release. Explicitly choose template scope. All **expected** enabled records × enabled locales × enabled sizes in that scope must be approved; no silently omitted blocked/stale variants. Generate verified ZIP with PNG, self-contained SVG, manifest, frozen snapshot and used image assets. The same page accepts a release ZIP for independent consistency verification. The audit and release history show which current variants differ from the released fingerprint.
6. Download project backup JSON, or restore one (existing project ID imports as a separate copy). The local previous snapshot can be recovered as a new project and revision conflicts refuse silent overwrite.

The default demo-repair CSV and fixture files are in examples/. An independently rendered sample archive examples/independent-interop-release.zip is included for the verification UI and command-line verifier; its reviews are explicitly synthetic test-only decisions, and its PNGs were rasterized in Inkscape with a synthetic independent measurement function, not by production Canvas.

## Why this is a studio rather than a batch utility

The core distinguishes mutable project data from committed template versions, draft editing, resolved dependencies, current per-artifact decisions and immutable release evidence. A single language-field change invalidates exactly its dependent output fingerprints. An unchanged variant reuses the compiled layout/QA cache. A release is defined by a complete explicit scope, not a set of files a user happened to export.

- Penpot already provides design variants, assets and export presets.
- ScribusGenerator already merges CSV/JSON records into templates and generates documents/PDF.
- InDesign already supports data merge and overset reports.

VariantPress focuses its constrained scope on the complete offline **variant production → dependency-specific review → complete verified release** lifecycle. This is differentiation from those workflows and previous portfolio products, not a claim that no other product can support such a workflow. See primary sources (ZIP: `VariantPressStudio/docs/PRIMARY-SOURCES.md`) and architecture (ZIP: `VariantPressStudio/docs/ARCHITECTURE.md`).

## Verification evidence and what remains open

| Gate | Evidence |
|---|---|
| State / dependencies / logic | 40 Node tests pass: schema, asset/backup hash, CSV, review stale, committed version/draft, release completeness, tamper checks, and inert view-construction contracts. |
| Large matrix | Actual Chromium Canvas metrics, 1,200 variants: 180.3 ms full build; one locale copy edit 57.6 ms, exactly 3 recomputed and 1,197 reused (single synthetic CI run, not a performance guarantee). |
| Native **SVG interoperability** | 12 normal frozen generated SVGs → Inkscape 1.4 PNG. 28 ZIP entries, independent Python verifier, 14 static PNGs decoded (12 outputs + 2 assets), all hashes and independent SVG reserialization agree. |
| Visual defect and correction | First generated nested SVG cover image visibly spilled outside its viewport in Inkscape despite intact hashes. Render policy v2 adds explicit outer user-space clip. Fresh normal outputs: 432 exterior background samples exact, 108 interior image samples non-background; all 48 text frames and 54 planned lines visible, minimum 5px ink/frame clearance. All 12 contact-sheet renditions visually inspected in independent output. |
| Local UI construction | Seven route constructors in both languages, blank/demo states, editor layer types, recovery and verification branches; duplicate DOM IDs detected/fixed and core semantic color contrast tests. This is an inert stub test, **not** real accessibility/layout or UI behavior. |
| **Actual browser UI, Canvas PNG, IndexedDB, keyboard, responsive layout** | **PASS (10 checkpoints)** on Chromium 151.0.7922.34: CSV six blockers repaired, normal JPEG canonical PNG and backup byte retention, unsupported SVG refused, 12 approvals, exact 3/4 stale transitions, numeric/keyboard/drag/undo/redo, actual Canvas release PNG/SVG and independent verification, separate-context restoration, IndexedDB revision conflict/recovery. 42/42 language/route/width combinations (7 × 2 × 320/390/768 CSS px) had exact content/viewport width and visible root overflow; 390px accessible names, audit scroll focus and keyboard passed. Zero page errors and external requests. |
| **Actual Canvas export evidence** | Real 12-variant release, 2,133,589 bytes, 28 members, 14 PNGs independently decoded (12 outputs + 2 used assets), 432 outside-image background samples exact RGB, 108 inside samples non-background. All 48 planned text frames and 55 lines visible, minimum 5px frame clearance. This CI output is evidenced by the recorded log; it is not the bundled Inkscape sample. |
| Limitations | CI generated screenshots but they were not manually inspected; the contact sheet above is the independently inspected Inkscape output. Physical iPhone, Safari/Firefox, device-specific touch behavior, screen reader/manual accessibility audit, real customer workflows and maximum asset/memory workloads were not tested. |

Read the verified browser result (ZIP: `VariantPressStudio/docs/evidence/browser-e2e-verified.json`), CI gate/history (ZIP: `VariantPressStudio/docs/CI-BROWSER-GATE.md`), and architecture (ZIP: `VariantPressStudio/docs/ARCHITECTURE.md`). Independent evidence is in ZIP: `VariantPressStudio/docs/evidence/`. Historical failures are retained; do not present the Inkscape output sheet as a browser UI screenshot. Different SVG renderers/fonts can still produce different raster results.

### Repeatable gates

Core, no install:

~~~
node --test tests/*.test.js
~~~

Independent verification, using already available Python + Pillow, Node and Inkscape (normal synthetic generated SVG only):

~~~
sh tools/verify_independent.sh ../new-independent-replay
python3 tools/verify_release.py examples/independent-interop-release.zip --decode-pixels
~~~

Actual browser acceptance, when a compatible **already installed** Chromium is available. Existing Python Playwright and Pillow are required; the script does not install a browser. If using an official browser in a different installed location, set VARIANTPRESS_CHROMIUM to its full executable path. Do not use a missing wrapper.

~~~
VARIANTPRESS_CHROMIUM=/path/to/installed/chromium python3 tests/browser_e2e.py --out ../new-browser-e2e
~~~

The [public standard-runner CI workflow](.github/workflows/browser-ci.yml) prioritizes the formal VariantPressStudio-v1.0.0.zip, checks its external SHA-256 sidecar and complete internal member manifest, and tests the exact archive (or a complete formal source checkout). It never treats an older dev ZIP as the formal version. The fourth development CI [passed](https://github.com/Masanori-Spec/variant-press-studio/actions/runs/52273204244); the formal packaging-specific workflow is provided for rerun. Earlier runs exposed and corrected the CSP wait, ambiguous JPEG locator, and mobile overflow. See CI gate (ZIP: `VariantPressStudio/docs/CI-BROWSER-GATE.md`).

The acceptance script navigates real pages, repairs CSV, imports a normal JPEG and rejects an unsupported static SVG, reviews all 12, verifies a three-variant stale edit and four-variant wide-version edit, edits with numeric/keyboard/drag/undo/redo, creates real PNG/SVG release and re-verifies it, downloads/restores backup in a separate browser context, exercises storage conflict recovery, checks seven routes in both languages at 320/390/768 CSS px without root clipping, accessible names and keyboard on 390px including a labelled locally scrolling audit table, real browser performance and screenshots. The fourth public CI passed this complete amended acceptance suite. Performance runs in a test-only external ES module under the same restrictive CSP; rendering/model/storage logic and the CSP are unchanged; responsive CSS and the audit scroll-region semantics were corrected. The harness uses locator expectations and read-only layout metrics, no evaluated page callbacks or CSP bypass. It stops at failing checks rather than pretending success. Use a fresh output directory.

## Product constraints and safety

- No external image/font assets included; the demo creates two geometric raster assets from original code. Imported static ordinary PNG/JPEG only, bounded 8 MiB input/asset, 4096 per side and 8 megapixels; decoded bitmap re-encode discards original metadata. Actual browser JPEG decoder/re-encode and backup retention passed in the third CI checkpoint; broader formats/cross-browser behavior are not guaranteed. No arbitrary SVG, remote URLs, animation, CMYK JPEG or active content import. Basic file admission is not a general sanitization or malware scanning guarantee.
- Layers: explicit opaque rect, plain text, raster image; integer geometry, cover/contain with integer crop, fixed size layout, simple LTR language profile. System generic fonts (not bundled); font context fingerprint uses sampled metrics, not a complete font identity check. Wrap at words then graphemes, normalize tab to spaces, trim break spaces; no full typographic line-break/kerning, RTL, complex shaping, vertical or rich paragraph engine. Actual visual review remains necessary. Text frames are clipped in preview/export; blockers prevent knowingly overflowing release. The SVG is self-contained for images, but text remains live and can rasterize differently in another font environment. No cross-device PNG byte equivalence guarantee.
- Safe margins are project-defined (not published platform requirements). Contrast check is a heuristic for known opaque backgrounds, not complete WCAG or accessibility certification; warnings can be reviewed, blockers cannot be approved.
- Limits: 16 locales/sizes/templates each, 250 records, 4,000 active variants, 40 layers/size layout, 50 versions/template, 100 assets/32 MiB total compressed asset bytes, 160 variants per explicit release scope, 100 MiB archive. Large assets and browsers with small quotas may be slow or fail saving. The performance test uses small synthetic assets, not a maximum memory claim.
- Edits persist after form Apply/Save, not before. Browser tab close, local storage clearing or a failed save can lose unsaved work; use local backups. Revision check prevents silent conflicting edits; previous state recoverable as copy. Actual IndexedDB restore and two-tab revision conflict/recovery passed the Chromium suite; browser-specific quota, crash recovery and device behavior are not guaranteed.
- Local approval and SHA are consistency checks only, not signatures, user authentication, collaborative review or protection against a party reauthoring the entire archive. Archive verification never executes or extracts members to a filesystem. The frozen snapshot records the local review state and explicit expected scope; it cannot establish that omitted axes were never intended by a human.
- Other browsers, physical devices and market demand have not been validated. No real client data, personal information, external communication or publication is included.

License: MIT. All demonstration text is fictional and artwork is original static synthetic geometry. Browser/OS fonts are not distributed.
