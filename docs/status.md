# SoEditor development status

## Current release — 2026-12-15

The `1.6.1` release updates the build and documentation toolchain. All 24 packages were published through GitHub OIDC and verified on npm. The CDN checks passed. See [1.6.1](releases/1.6.1.md).

## Previous release — 2026-10-24

The `1.6.0` release was published through the protected npm workflow and verified against public npm/CDN endpoints. It adds compact multilingual color controls, HEXA/RGBA/HSVA input, opaque initial drafts, precise hue state and lazy global companions. Bilingual examples and downloads now pin 1.6.0; live `/deployment.json` identifies the deployed documentation commit. See [1.6.0](releases/1.6.0.md).

## Published baseline — 2026-10-07

The `1.5.0` release was published on 2026-10-07 with all 24 public packages
verified through public npm/CDN endpoints. It includes opt-in paste choices, precise Source formatting errors,
safe element unwrapping, content-base image previews and the accumulated CMS
dialog and HTML-preservation fixes. See [1.5.0](releases/1.5.0.md) for current
release evidence. The bilingual documentation, runnable examples and downloads
pin published 1.5.0. The live `/deployment.json` identifies the deployed
documentation commit; local builds alone do not prove deployment.

## Current verification boundaries

- Current automated results and raw evidence: [optimization acceptance](cms-followup-2026-09-08.zh-CN.md).
- Real Safari, operating-system IME, Office clipboard and assistive technology: [manual qualification record](cms-manual-qualification.zh-CN.md), pending actual execution.
- A historical package version or HEAD alone does not identify the modified worktree; use the recorded file hashes and final artifacts.
- Publication status is not refreshed by local builds or release-artifact audits.

## Historical evidence

- [WS1–WS6 loading and editing acceptance](wysiwyg-source-evidence.zh-CN.md).
- [2026-09-06 CMS UX implementation and acceptance](cms-ux-improvement-plan.zh-CN.md).
- [Earlier large-document count-cache measurement](large-document-performance.zh-CN.md).
- [Historical release decision](wysiwyg-release-decision.md).

See [PRODUCT.md](PRODUCT.md), [ROADMAP.md](ROADMAP.md), and [wysiwyg-editor.md](wysiwyg-editor.md) for product authority.
