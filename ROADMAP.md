# Roadmap

Summer 2026: BrainWaves revival for high school. Execution detail lives in `TODOS.md` — this file is the strategic layer. If the two disagree, `TODOS.md` wins.

## V1 / V1.1 — classroom MVP

Ship a signed-off Muse classroom loop: Design → Collect → Clean → Analyze, including **custom experiments** (P0; they worked in the 2017–2020 app and must work again). **Shipped as v1.0.0 on 2026-08-11.** v1.1.0 (2026-10-01) shipped the V1.5 redesign surfaces below. v1.2.0 (2026-11-18) added the feasibility check; v1.2.1 (2026-11-19) fixed analysis and Muse marker timing.

- [x] Cut Emotiv SDK
- [x] Muse + Neurosity first-party drivers (`EEGDriver` registry)
- [x] LSL outlets for connected first-party devices (epochs + stimulus markers)
- [x] External LSL inlet in headset setup (when liblsl is available)
- [x] Restore custom-experiment authoring (see TODOS — P0)
- [x] QA built-in + custom experiments on Muse hardware
- [x] First release dry-run (`v1.0.0-rc.1`) + packaged-app smoke
- [ ] Cross-platform LSL packaging verification (macOS x64, Windows, Linux)

CSV is still the system of record. Using LSL *internally* for recording is not a V1 goal.

## V1.5 — playtest-driven redesign

Fix what the first naive playtest (`docs/uxr/playtest_naive_1.md`, 2026-09-18) showed: unclear starting point and next action, headset setup, the Explore lessons, and a Clean → Analyze workflow that did not hold together. Plan: `docs/uxr/playtest_naive_1_design_implementation_plan.md` (gitignored). Each surface went Storybook design → approval → integration.

- [x] WS1 Navigation shell and Home (#269)
- [x] WS2 Headset setup and connection (#272, #274)
- [x] WS3 Explore lessons, including the eyes-closed activity (#282, #286)
- [x] WS4 Prepare steps and preview (#276, #281)
- [x] WS5 Participant screens, early exit and incomplete runs (#273, #275, #279)
- [x] WS6 Clean (#280, #285)
- [x] WS7 Analyze (#277, #284)
- [x] WS8 manual QA on real hardware (2026-10: Explore and Faces/Houses on a Muse)
- [ ] Review the instructional-content prototype (#333–#337, merged 2026-11-20, unreleased): pedagogy first, then hardware QA
- [ ] Full UXR playtest (replaces the "second naive playtest")
- [ ] Fixes and language PR from the playtest, then the next release

**Demo Day (2026-11-19) and Launch Night (2026-11-18): done.** The V1.5 journey plus the feasibility check (shipped in v1.2.0) ran on controlled Apple Silicon hardware with no new bugs.

**Mozilla Human-Scale AI Incubator application: submitted 2026-11-20, awaiting decision.** See `docs/Mozilla Human-Scale AI — Strategic Analysis.md` for the full strategy. In short: Mozilla would fund the core technology half of V3 (hardening the local-AI layer, open reusable components and documentation, deployment engineering), while the Humanity AI fellowship would fund the teacher fellows and classroom adoption. The application frames our V3 architecture — rules decide, model phrases; teacher-governable Socratic questioning; structured-specification compilation — as a novel Human-Scale AI system, not a generic chatbot. Award-contingent work is tracked in TODOS.

Known gap: the Collect pre-run screen never got its own redesign.
Epoch-reviewer guided mode stays a V1.5+ item, contingent on the playtest.

## V2 — lesson content

- [ ] Neuro content from Steve Azeka (2017 classroom material)
- [ ] Data-science content from Teon Brooks
- [ ] In-app lesson surface (static markdown first)

## V3 — AI-powered data analysis (proposed for Mozilla funding)

The V3 architecture is the technology story in the Mozilla Human-Scale AI Incubator application. See `docs/Mozilla Human-Scale AI — Strategic Analysis.md` for the full design: rules-decide/model-phrases, three constrained modes (intention-to-code translator, Socratic questioner, in-lab troubleshooter), teacher-governable content via context/retrieval rather than weight fine-tuning, and local open-weight models benchmarked on school hardware. If awarded, year-one funding ($300k) hardens this layer and ships it across fellows' classrooms; years 2–3 expand to per-teacher adapters and cross-science transfer.
- [ ] **Emit tidy trial-level data from the collection layer.** De-specialize from ERP-only averaged waveforms. Blocks everything below. *(Scope first — likely the largest hidden work item.)*
- [ ] **Write/audit the statistical curriculum.** Normal vs. non-normal, categorical vs. ordinal, paired vs. independent, p-values. The analysis UI is unusable without it and does not teach it.
- [ ] **Build the specification → compiler loop.** Four-slot structure declaration with custom iconography → unfiltered test palette (6 tests + non-parametric siblings) → generated Python, visible and editable, run client-side in Pyodide. Predict-before-you-run enforced and logged; effect size always adjacent to p. No free-text input; no output that narrows, ranks, or recommends a test.
- [ ] **Generalize the data curation layer.** Condition-blind unit review, failure-class tagging, threshold inferred from the student's own calls, exclusion log exported as a writeup artifact. Cut seams for a second instrument; don't build a plugin loader yet.
- [ ] **Ship post-submission agentic review.** Overnight, interrogative-only output, process not conclusions, identical artifact to student and teacher, never scored.

## Later

- Muse S Athena (Gen 3)
- Neurosity polish (only if a partner classroom owns Crowns)
- ~~Type lab.js / strip leftover jsPsych strings~~ → jsPsych is now a **supported runtime** for imported timelines (v1 shipped 2026-08-21)
- Lesson surface beyond markdown (block-based / notebooks)

## Deliberate dual systems (not debt)

- Live EEG in a `<webview>` (thread isolation) vs canvas epoch reviewer (high-frequency interactive) vs Pyodide SVG (static MNE/matplotlib).
- BLE `EEGDriver` (Muse / Neurosity) vs LSL inlet (external recorder). Inlet `injectMarker` is a **no-op on purpose** — the external recorder owns markers. First-party runs still `injectMarker` locally and `sendMarker` to the LSL outlet.
