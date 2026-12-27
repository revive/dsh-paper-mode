# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] - 2026-12-27

### Changed

- **Requires DSH `^0.4.0-rc.1`.** `engines.dsh` moved from `^0.3.0-rc.2`; the 1.5 range rejects a 0.4 prerelease. Users on DSH 0.3.x stay on 1.5.0.
- **The workflow tool is gone.** DSH 0.3.0-rc.3 removed `@deepseek-ai/dsh-workflow-ptc`, `@deepseek-ai/dsh-tool-workflow`, their engine, and the `workflowEngine` isolation. The two rows and the `delegation` group that carried them are removed; `tool-subagent-control`, `tool-subagent`, and `tool-subagent-fork` are now flat rows, matching the shipped standard preset. Subagents remain the way to run parallel literature sweeps, chapter drafts, and independent review.
- The dependency matrix, both READMEs, and the detail pages drop "workflow" from the tool list and describe the subagent rows instead of the delegation group.
- `scripts/check-bundle.mjs` now walks into `cordis:group` rows when resolving packages. The workflow rows sat inside a group, so the previous check resolved only top-level rows and reported one error (the version range) where there were three.

### Verified

- Every row, including nested group rows, resolves against 0.4.0-rc.1; `engines.dsh` accepts it; the standard-preset comparison reports no row this preset names missing from the shipped set.
- The configuration fields this preset sets all still exist in 0.4.0-rc.1: `tool-fs.applyPatch`, `tool-fs-search.sampleOverCapGlobResults`, `skill-filesystem.customSkillDirs`, `tool-todo.allowParallelInProgress`, `tool-web.fetch`/`searchTimeoutMs`, `compaction-tool-result-pruner.thresholdChars`/`headChars`/`tailChars`, `tool-subagent.provider`/`toolName`/`modelSelection`/`modelDiscovery`, `tool-subagent-control.interrupt`.
- Upgrade guides applied: `v0.3.0-rc.3/workflow-ralph-removal`. Checked and not applicable: `compaction-basic-retain-keys` and `compaction-pressure-trigger` (this preset sets no compaction config), `subagent-results` (no `outputSchema`), `tool-registry-selector` and `agent-tool-presentation` (never mounted), `cordis-std-timer`, `workspace-*`, `session-*`, `forge-*`, `cua-*`, `pi-ai-*`, and the client UI items (surfaces this preset does not touch).
- An isolated profile installs the 1.6.0 tarball on 0.4.0-rc.1 and starts with no refusal.

## [1.5.0] - 2026-12-15

### Changed

- **Requires DSH `^0.3.0-rc.2`.** `engines.dsh` moved from `>=0.2.2-rc.3 <0.4.0` to `^0.3.0-rc.2`. The old range never matched a 0.3 prerelease: SemVer excludes a prerelease unless a comparator names the same major.minor.patch, so `0.3.0-rc.2` was refused at install and at startup even though it sat inside the stated bounds. Users still on DSH 0.2.x stay on 1.4.0.
- **`tool-office` became `tool-document`.** DSH 0.2.3-alpha.2 renamed the package to `@deepseek-ai/dsh-tool-document`, the row to `tool-document`, and the tools to `document_render`, `document_convert`, and `document_recalculate`. The preset row, the LaTeX skill's PDF-inspection step, and the dependency matrix follow the rename; the `office` activation skill keeps its name.
- Badges and the requirements table in both READMEs state the new range; `docs/DEPENDENCIES.md` adds a 1.5.x row to the compatibility matrix.

### Verified

- Every preset row resolves against 0.3.0-rc.2, and `engines.dsh` accepts it.
- The configuration fields this preset sets all still exist in 0.3.0-rc.2: `tool-fs.applyPatch`, `tool-fs-search.sampleOverCapGlobResults`, `skill-filesystem.customSkillDirs`, `tool-todo.allowParallelInProgress`, `tool-web.fetch`/`searchTimeoutMs`, `compaction-tool-result-pruner.thresholdChars`/`headChars`/`tailChars`, `tool-subagent.provider`/`toolName`/`modelSelection`/`modelDiscovery`, `tool-subagent-control.interrupt`, `workflow-ptc.provider`.
- Upgrade guides applied: `v0.2.3-alpha.2/office-tools-renamed-document`. Checked and not applicable: `apply-patch-default-on` (this preset states `applyPatch: false` explicitly), `upstream-skills-base-row` (the `skill` row stays enabled), `tool-registry-roots` and `subagent-model-selection-live-setting` (internal APIs, and the row config fields are unchanged), `office-single-skill` (the preset never named the per-format skills), `working-directory-tool-removed` (never mounted), and the 0.3.0 `client-ui-rewind-removed` and `cua-*` items (packages this preset never mounts).

## [1.4.0] - 2026-11-22

### Added

- `paper-decisions` skill: a decision record for papers revised across sessions. It keeps two files in the paper repository — an append-only `decisions.md` (date, type, trigger, options, criteria, ruling, reason, impact, status) and a living `theory-map.md` (theory → construct → operationalization → section → test, with a Mermaid graph) — and specifies the loop that makes them useful: read the relevant rulings before a structural revision, ask the user when a new change contradicts one, append after, and mark superseded entries instead of deleting them.
- Literature decisions are covered by the same log: why a paper was kept, dropped, or only mentioned in the discussion, with the criteria recorded rather than a bare "not relevant".
- A conflict-check procedure: compress each settled ruling into a testable proposition, compare it against the abstract and introduction's promises, the hypotheses and model, and the conclusion, then report mutual exclusion, tension, or no conflict — with locations and suggested precedence, without editing on its own.
- One persona line points at the skill and fixes the trigger: a user comment, or the model restructuring on its own.

### Changed

- The persona grows by about 90 characters (3,482 → 3,572); the skill carries the detail, so nothing else is added to the standing prompt.

### Notes

- Mermaid renders in Typora, Obsidian, and GitHub, but not in the DSH chat renderer, which has no diagram support; the skill therefore tells the model to use a table or an outline in chat and to keep the Mermaid block for the file.
- The record stores decisions and their reasons, not model reasoning traces: internal reasoning cannot be reviewed, so logging it would only add noise.

## [1.3.0] - 2026-11-19

### Added

- Four behavioural rules in the persona, each aimed at a failure mode seen in a real humanities session:
  - **Diagnosis ships with the smallest usable draft.** A complaint such as "this section doesn't read clearly" is a revision request, not a question: the problem list must be followed by pasteable replacement text for that passage.
  - **Rewrite, rewrite-again, and polish requests deliver the artefact**, not a description of what the artefact should contain.
  - **State the kind of study and why the materials belong together** when framing a research question; materials that each stand alone do not make a systemic problem.
  - **Workspace drafts are material, not instructions.** A draft left by an earlier session is not the text the user is asking about, and it carries no presumption of correctness; cite it in one line instead of turning the answer into a review of it. This one is preventive: it rests on a single observed case.

### Changed

- Persona compressed from 3,950 to 3,482 characters while gaining the four rules above. The LaTeX section drops from 1,227 to 471 characters: engine choice, project layout, bibliography backends, log triage, and submission checks now live only in the `latex-paper` skill, which the persona instructs the model to load before touching a `.tex` project.
- Generic English mechanics advice (subject-verb agreement, articles) removed from the persona; it restated what the model already does.
- README notes the persona's size as about 3,500 characters.

### Evidence

- Rule 1 and 2 were A/B tested on the same model: draft delivery rose from 1/2 to 2/2 runs, and the "two-variant inconsistency" catch from 1/2 to 2/2.
- Rule 3 raised the "why must these be examined together" framing from 0/2 to 2/2.
- Compression was regression-tested on the Debian `gbt7714.sty` task (2/2 correct package, versus 2/3 before) and the topic-narrowing task (unchanged). Two replicates per cell, one model, two tasks: this shows no observed regression, not equivalence.

## [1.2.1] - 2026-11-19

### Removed

- The `topics` workflow. Repository topics are now set once by hand (About → Topics, or `.github/scripts/set-topics.sh`). Syncing them from CI required storing a repository-administration token, and topics are not a delivery channel for a bundle that is discovered through the DSH plugin market and npm keywords. The list also drops from 15 to 6 topics, keeping only the ones narrow enough to surface anything.

## [1.2.0] - 2026-11-19

### Added

- Bundled `latex-paper` skill (workflow, five references, two build scripts, and project templates) mounted through `skill-filesystem`, with engine detection, `latexmk`/manual build fallback, error and undefined-reference gates, and PDF layout checks.
- Linux and macOS are first-class hosts: the preset keeps the complementary bash/PowerShell rows, and the new scripts are POSIX `bash`.
- `scripts/check-bundle.mjs`: validates the manifest, patch YAML, locale files, detail documents, skill frontmatter and scripts, workflows, LF line endings, and packed contents; resolves every plugin row against an installed DSH when available.
- GitHub Actions: `validate` (checks, pack inspection, DSH floor compatibility) and `release` (tag-verified pack, CHANGELOG notes, tarball, SHA-256).
- `topics` workflow and `.github/topics.txt` for repository-topic discoverability.
- Bilingual documentation: English README (default) and `README.zh-CN.md`; the Plugins detail page is split into `docs/DETAIL.en.md` and `docs/DETAIL.zh.md`.
- `docs/DEPENDENCIES.md`: dependency matrix, compatibility policy, and external-tool install table.
- `docs/PROMPT-LANGUAGE.md`: a 60-run comparison of the Chinese methodology prompt against an English translation, with the measured token cost and the reason the bundle keeps one canonical prompt.

### Changed

- Package renamed from `@local/dsh-paper-preset` to `dsh-paper-mode`; `private` removed, and `publishConfig`, `homepage`, `bugs`, keywords, and `packageManager` added.
- Persona adds a LaTeX section, asks for the delivery format during alignment, and treats LaTeX as a first-class deliverable.
- Detail pages, README, and dependency notes now document the Linux/macOS shell, TeX toolchain, and CJK font requirements.

### Removed

- `docs/DETAIL.md`, replaced by the bilingual detail pages.

## [1.1.0] - 2026-11-19

### Added

- Initial public snapshot of the paper-writing preset: a standing Chinese methodology prompt, 17 plugin rows, Chinese and English Plugins-page locale files, an icon, and the MIT license.

[1.6.0]: https://github.com/revive/dsh-paper-mode/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/revive/dsh-paper-mode/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/revive/dsh-paper-mode/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/revive/dsh-paper-mode/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/revive/dsh-paper-mode/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/revive/dsh-paper-mode/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/revive/dsh-paper-mode/releases/tag/v1.1.0
