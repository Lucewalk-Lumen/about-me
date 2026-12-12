
## 2026-12-12 · Incremental package updates

- erp-teaching-team bumped to **v1.1.0** — added implementation coaching, data-migration and document-flow / permission-design references; repository synced from the release package.
- course-tutor v3.0.0 repository refreshed from the 12-06 build — digital-textbook shell, theme engine and design references updated; added check_question_count.py to the MCQ-paper skill.

## 2026-12-05 · Repository sync with local release packages

- Synced 10 existing package repositories to their current local release versions: college-competition-coaching-team 1.1.0, course-tutor 3.0.0, academic-literature-analysis-team 1.0.2, campus-ppt-helper 1.0.5, kb-library-team 1.1.1, fde-frontline-team 1.1.0, mplus-stats-coach 1.0.1, teaching-helper-team 2.1.1, touyan-expert-team 1.0.1, workbuddy-expert-studio 1.2.2;
- Published four new public source repositories: course-companion 3.0.2, genai-literacy-auditor 1.1.0, media-demand-recon 1.0.1, opc-market-insight-team 2.0.0;
- Aligned obhrm-brain-trust 2.0.0, ghost-workspace-hunter 2.0.0 and obhrm-research-collaboration-team 1.4.0 with their local release packages.
# Cross-package Changelog

> **Version source of truth**: the `version` field in each package's `.codebuddy-plugin/plugin.json`.
> Detailed per-package history lives in each package's own `CHANGELOG.md`.

## 2026-12-05 · OBHRM line: landing page, direction change and alignment report

- Added `obhrm-research-innovation-studio` (**paid**, v1.4.0) as a **public landing page** repository — capabilities, grounding and install path documented; no package source in the repo, consistent with the collaboration-team landing page;
- `obhrm-brain-trust` **changed direction** to **v2.0.0** — from the former four-library reference tool (theory/scale/R/textbook) to a course-learning companion (course guide + textbook lecturer + scale-interpretation, 12 chapters / 31 sections, locate–explain–self-test). The source repository was updated accordingly; the old four-library build is retired, not merged;
- Added the alignment verification report under `docs/` (`OBHRM三专家团_迭代对齐与一致性核验报告_20261205.md`): the paid studio package is byte-identical to its final 1.4.0 build, all 11 review findings are independently re-verified, and cross-package differences are positioning differences, not missed iterations;
- Catalog entries (EN/ZH) updated for the direction change and the new paid landing page.

## 2026-10-24 · kb-library-team structure fix

- Restored the missing `.codebuddy-plugin/plugin.json` (the source zip was shipped incomplete);
- Briefly restructured to a single agent, then **reverted to team structure (7 agents)** after author confirmation — v1.0.5 is team-type;
- Author metadata normalized to `Xing Bu <the author's verified email>`.

## 2026-10-24 · Alignment with the published expert list

- HRM line corrected: removed `hrm-solution-team` 1.1.2; the current package is **`hrm-advisory-corps` (HRM Advisory Corps) v1.0.1** (under review on the platform);
- Added `fde-frontline-team` (FDE Frontline Deployment Team) v1.0.0, `distill` v1.0.3 and `ai-butler` (Teacher Workbench) v1.1.4 (UMAS card format);
- `course-tutor` 2.4.0 confirmed as **full source** (all `course_*.py` scripts, `data_hub_config.json` and the student variant included);
- `kb-library-team` (KB Library Team, team-type) moved from `skills/` to **`experts/`** — 17 published experts / 1 skill in total.

## 2026-10-24 · Closed-source & ownership cleanup

- `obhrm-research-collaboration-team` moved to **closed-source distribution**: directory removed from the public repo, index entry retained, distributed via the WorkBuddy Expert Center only;
- Removed per author decision (non-owned or unneeded): `course-companion`, `enterprise-docs-organizer`, `obsidian-knowledge-governance-team`, `system-setup-team`, `wiki-kb-team`, `workbuddy-universal-mentor`, `brand-knowledge-base`, `kb-organizer`, `personal-knowledge-architect`, `llm-wiki`;
- Authorship normalized to `Xing Bu`: `mplus-stats-coach`, `distill`;
- `course-tutor` upgraded 2.3.1 → **2.4.0** (desktop release).

## 2026-10-23 · Initial baseline

| Package | Baseline | Form | Notes |
|---|---|---|---|
| teaching-helper-team | 1.1.2 | source | zip was stale (1.1.1), source is authoritative |
| obhrm-research-collaboration-team | 1.0.1 | source + zip | version 1.0.0 had been reused; this one is canonical |
| obhrm-brain-trust | 1.0.3 | zip + source | see rename history in README |
| hrm-solution-team | 1.1.2 | source + zip | later replaced by hrm-advisory-corps |
| workbuddy-expert-studio | 1.0.2 | zip | local manifest dir was stale (1.0.0) |
| course-companion | 2.4.0 | zip | desktop copy newer than the drive copy |
| course-tutor | 2.3.1 | zip + src | later upgraded to 2.4.0 |
| others | 1.0.x / 0.3.1 | see README | — |

## Conventions

1. Version numbers only increase and are never reused; the `version` field is the single source of truth;
2. Renamed packages keep one release note "(formerly ...)", then the old name is dropped;
3. Every cross-package release attaches a precheck record in `docs/`.

## 2026-10-24 · Brand & architecture

- The collection split into **per-product repositories** (16 experts + 1 skill), each with an in-depth English README and a collapsible Chinese section;
- This hub was renamed **lucewalk-lumen** (Lumen: the luminous measure — light walked into work) and rebuilt as the brand catalog: three product lines (Research / Teaching / Practice & Tooling);
- Brand narrative formalized: grounded knowledge, compliance-first engineering, one product one repository;
- The old combined release was retired; per-product releases now carry the packages.
