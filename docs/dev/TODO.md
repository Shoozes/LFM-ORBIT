# TODO

Owner: maintainers of unfinished release and operational work. Keep this file limited to active tasks; current architecture is [ARCHITECTURE.md](ARCHITECTURE.md), product proof is the root [README](../../README.md), and historical work is in Git, the [summary-bank archive](archive/summary_bank_history.json), and the [documentation compaction archive](archive/2026-08-04-integrity-review/README.md).

## P1

### Task: Make the hosted evidence demo interactive without a provider dependency

What: extend the existing hosted saved-package route into a small, interactive mission replay, using a deterministic, refreshed set of public-release-cleared sample packages. Keep the existing three candidate/review/abstain cases as controls. This is a demo enhancement, not a new live satellite service.

Why: visitors should be able to select an evidence packet, step through scan, retention and ground review, inspect the before/after imagery and compare raw-versus-retained payload, then inspect or download the compact proof. The demo should remain usable on a static HTTPS origin even when model initialization, network access or local storage fails.

Where: `source/frontend/public/demo-packages/index.json`, its referenced assets, `docs/dev/SEEDED_DATA_REGISTRY.md`, the existing hosted route, and `docs/user/HOSTED_DEMO.md`. Reuse the existing package validator, replay evidence and hosted test path. Do not duplicate the full application or introduce a new server.

How/When:
- First inventory the current hosted build and its existing interactions. Add only missing actions. Reuse cached, source-backed assets wherever possible; refresh a small curated set only when review freshness or a distinct scenario warrants it. Bind each release package to an observation date/window, source, permission/attribution, exact asset hashes and a scoring basis. Clearly label real saved observations, synthetic examples and candidate/abstain outcomes. Newer does not mean live.
- Keep the model-free default functional. Use the existing opt-in Wllama/llama.cpp-based text reasoning route and pinned browser model only after the separate redistribution/attribution gate below is satisfied. Keep model download explicit, show progress/cancel/error, and retain a model-free replay fallback. Text-packet reasoning must not be described as image-conditioned inference.
- No free API dependency for the default demo. A separately reviewed optional data refresh source may be evaluated for licensing, reproducibility, rate limits and CORS; cache and validate any approved output before publication. Never embed API keys, auto-fetch live imagery on visitor load, or silently change the frozen observation set.
- Publish only reviewed product files, public documentation and release-cleared sample assets. Exclude local development/workflow manifests, private data, credentials and machine-specific state from the branch and deployed artifact. Inspect the exact proposed diff and built static file inventory before deployment.
- Use an offline, bounded implementation and test pass first. No new model training, model promotion, model download, provider request or public deployment is authorized by this task description.

Done when: one real saved-package replay completes on a static preview with clear source dates, review/abstain semantics, visible packet retention, reproducible proof and no backend request. A freshly seeded package passes the existing provenance/asset validation; malformed or missing assets fail visibly. Model-disabled, network-unavailable and unsupported-browser states preserve replay. Only claim the optional browser model or iOS execution after their existing separate gates pass.

Verification: frozen existing package regressions, model-free Pages artifact and project-path smoke, offline replay and controlled network checks, narrow viewport and keyboard accessibility, negative package/asset controls and scoped publication diff. Record initial bytes transferred, time to first usable replay, proof equality for same seed, and model initialization/inference separately when authorized. Retain failure evidence; do not rerun the old proof unless its inputs changed.

### Task: Approve the public browser-model handoff

What: resolve derivative GGUF redistribution, upstream terms, attribution, pinned revision, and displayed model metadata.

Why: the default Pages artifact must remain saved-packages-only until the 219 MB browser artifact is legally publishable.

Where: `source/frontend/hosted/model-manifest.json`, `docs/model/orbit_model_handoff.json`, `docs/dev/MODEL_HANDOFF.md`, and `docs/legal/THIRD_PARTY_NOTICES.md`.

How/When: owner/legal review the source model card and derivative handoff before enabling `VITE_HOSTED_MODEL_ENABLED=true` in a public deployment.

Done when: the approved terms and attribution match the manifest and notices, and an owner records the promotion decision.

Verification: run the explicit model-enabled build and the release-only model proof only after approval.

### Task: Verify iOS Safari model behavior after licensing approval

What: exercise the HTTPS model-enabled route on a real supported iOS Safari device.

Why: local Chromium cannot prove WebAssembly, storage, secure-context, and single-thread behavior on mobile Safari.

Where: hosted model entry, `useBrowserModel.ts`, Wllama runtime, and the deployed HTTPS origin.

How/When: use the pinned manifest over HTTPS; record initial transfer, local response, cancellation, reload, and cached reuse without backend traffic.

Done when: the device completes the supported text path with readable fallback/error state and no unsafe cross-origin or backend dependency.

Verification: attach device/browser/version and network evidence to the release review; keep public wording limited to the tested device matrix.

### Task: Verify preserved submission references

What: confirm that the preserved branch/tag references resolve to the intended historical submission.

Why: archive provenance is an external Git state, not something local tests can infer from current source.

Where: repository refs, `docs/dev/REPOSITORY_BOUNDARY.md`, and the history archive.

How/When: authenticated `git ls-remote --heads --tags origin` followed by immutable `git show` checks.

Done when: the intended refs are confirmed or an owner-approved replacement is recorded without changing unrelated history.

Verification: compare commit identity and repository boundary before documenting the result.

## Scope boundary

No local production stub is currently scheduled. Optional `mmproj` support and broader live-provider/model lanes remain explicitly gated capabilities; they must not be described as shipped until their runtime contracts and proof tests exist.
