# GorgonBuilder — Repository Current State

**Last updated:** 2026-12-18  
**Canonical repository:** `Zaelious/GorgonBuilder`  
**Default branch:** `main`

## Current Status

T0001–T0009 and T0009-F1 are merged and customer-accepted. The planner runs on verified v490 data, normalized runtime lookups and BuildDocument v1/local autosave. T0008 supplies independent skill/ability bars; T0009 adds nine always-visible primary equipment rows, official item icons with fallbacks, collapsed other slots, item search and persistent equip/replace/clear. T0009-F1 removes duplicated expanded headings and makes official OffHand/OffHandShield alternatives mutually exclusive in one loadout position, preserving exact source slots and explicit legacy conflict recovery. T0010 treasure-mod editing is now merged and customer accepted, including inline Available/Selected, source-backed item/skill filtering, compact item STATS and ability Relevant Mods. T0011 pure CharacterSheet/Storage parsing is completed and merged. The browser-local My Items workflow is merged via T0011-F1. **T0011-F2 and T0011-F3 have been accepted and merged** via PRs #25/#26. F2 enables editable working imported treasure powers with unified Selected/STATS and restore; F3 adds live exact-instance Equipped/Unequip and repeated equip/replace/unequip in the general My Items dialog while preserving one-shot slot pickers before modifier aggregation; damage calculations, CurrentStats validation and remote save/share remain future work. Actual customer-export ID/power/tier reference-resolution still requires private hands-on checking. T0008-F1 was subsequently customer-accepted and merged in PR #27 with corrected imported levels and improved ability controls. T0010-F1 is now customer-accepted and squash-merged in PR #28, with shared equipment-wide mod search/filters, compact source metadata, a single shared help disclosure and confirmed Clear build. **T0012 is customer-accepted and squash-merged in [PR #29](https://github.com/Zaelious/GorgonBuilder/pull/29) as `c611f72`**: deterministic build-wide modifier aggregation, conservative official mappings, editable working imported powers separate from candidates, provenance, unsupported effects, and confidence states. T0013's pure per-ability damage engine is merged via [PR #32](https://github.com/Zaelious/GorgonBuilder/pull/32), commit `86c2e34`: exact skill/ability/damage applicability, original-base Skill Base contribution, per-source breakdowns and explicitly provisional formula stages. The T0014 results UI is merged in PR #34; Spark integration is merged via T0015/PR #42, and real-game formula validation is still pending. T0022's visual redesign is merged in [PR #31](https://github.com/Zaelious/GorgonBuilder/pull/31). **T0014** was customer accepted and squash-merged as [PR #34](https://github.com/Zaelious/GorgonBuilder/pull/34), commit `19a26bf`, with 851 passing tests, green CI and desktop/mobile real-Chromium scroll regression. It added opt-in Damage analysis, target dummy, ability breakdown, session-persistent Respect Skill Level, offhand warning cleanup, two exact Mock prose rules and documented Burst thresholds. Remaining treasure effects across all combat skills have not been modeled. **T0013-F1** is customer-accepted and squash-merged via PR #36 (`acfdfcf`) on 2026-11-04: complete v490 inventory, broad static direct-damage mappings, corrected four-part coverage reporting and labeled Burst estimates. Product-owner checks, final-head GitHub CI and Cloudflare preview passed. **T0010-F2** was customer-accepted and squash-merged via PR #38 (`34d7cd7`) on 2026-11-04. **Earlier merged:** T0008-F2 was customer-accepted and squash-merged via [PR #39](https://github.com/Zaelious/GorgonBuilder/pull/39) (`3aff873`) on 2026-11-04. T0013-F2 was customer-accepted and squash-merged via [PR #40](https://github.com/Zaelious/GorgonBuilder/pull/40) (`696c01a`) on 2026-11-05, after 1,096 passing tests and successful GitHub CI/Cloudflare checks. Its critical formulas remain Estimated pending actual Project Gorgon measurements. **T0014-F1** is accepted and merged via PR #41 (`430f92b`), covering session-only Stampede stacking, player While Stunned and source-backed damage procs. **Latest merged: T0015** is accepted and squash-merged 2026-11-06 via [PR #42](https://github.com/Zaelious/GorgonBuilder/pull/42), commit `ff9745a`, with 1,272 passing tests. Mastery Sparks are now integrated into ability damage, with the R1 visual redesign and the game-measured 0–30 effective Continuous Trampling contributions at 2 s reuse / 60 s duration; broader mechanics remain Estimated. See [T0015 verification](T0015_Verification.md).

## Completed Tickets

- **T0015 — Mastery Spark Simulation, UI, and Damage Integration** (customer-accepted and squash-merged 2026-11-06 via [PR #42](https://github.com/Zaelious/GorgonBuilder/pull/42), `ff9745a`). No/Simulated/Actual results, seeded 110-roll Skill Damage Sparks on offensive slots, versioned result validation, expected values separately from simulation, item-owned persistence and damage provenance. R1 improves prominence above treasure mods and corrects Stampede's manual range to 0–30 effective contributions. CI passed 1,272 tests; 1440/375/320px browser checks passed. [Verification](T0015_Verification.md).
- **T0014-F1 — Stampede Stacking and Chance-Based Damage Proc Scenarios** (customer-accepted and squash-merged 2026-11-06 via [PR #41](https://github.com/Zaelious/GorgonBuilder/pull/41), `430f92b`). Exact tier-based Stampede stacking, five chance-damage families and player While Stunned scenario; criticals remain independent. See [verification](T0014_F1_Verification.md). Formula ordering/proc interactions remain Estimated or Unavailable as documented.

- **T0013-F2 — Imported Anatomy/Phrenology Critical Hits and Target Conditions** (customer-accepted, squash-merged 2026-11-05 via [PR #40](https://github.com/Zaelious/GorgonBuilder/pull/40), `696c01a`). Official v490 critical systems/chance subskill notes, imported/manual creature-specific levels, crit gear, separated downstream critical/expected damage, and narrow creature/Elite conditions; BuildDocument v1 unchanged. 1,096 tests and GitHub CI/Cloudflare passed, with browser smokes at 1440/375/320 px. Actual critical formulas remain provisional and require the controlled [verification](T0013_F2_Verification.md). Product owner waived two optional public explanatory-text changes.

- **T0008-F2 — Ability Role Labels, Relevant Mods and Variant Picker Consolidation** (customer-accepted and merged 2026-11-04 via [PR #39](https://github.com/Zaelious/GorgonBuilder/pull/39), `3aff873`). Official ability roles and family grouping, Relevant Mods applicability, required-active-skill coverage correction; see [verification](T0008_F2_Verification.md).

- **T0010-F2 — Responsive Mod Search and Compact Public Damage Breakdown** (customer-accepted and squash-merged 2026-11-04 via [PR #38](https://github.com/Zaelious/GorgonBuilder/pull/38), `34d7cd73f948903ba602ad26bd21410efb1dbeab`). Search is responsive with 190 ms debounced filtering, includes Available and Selected working mods with independent counts and intact original edit indices, and restores a default-collapsed named/numerical Damage breakdown while keeping long diagnostic inventories developer-only. 1,042 tests passed; final-head GitHub CI and Cloudflare checks succeeded; six Chromium dev/preview viewport scenarios (1440/375/320 px) passed. Customer accepted the final presentation. [Verification](T0010_F2_Verification.md).

- **T0013-F1 — Combat Treasure Effect Coverage and Burst Estimate** (customer-accepted and squash-merged 2026-11-04 via [PR #36](https://github.com/Zaelious/GorgonBuilder/pull/36), `acfdfcf58e22e7d1c2fcd7fef0e3379f6e27484a`). 1,009 tests, final-head CI, Cloudflare preview and customer manual checks passed. Inventoried 1,947 powers/52,039 effect entries in pinned v490. Full direct-damage coverage across combat-skill entries: 59.64% (65.89% including partial); among unconditional flat/percent/Skill Base: 89.48% full, 98.88% with partial. Generic/AnySkill reported separately. Remaining formula stacking remains provisional; important follow-up warning/coverage nuances are scheduled below. [Verification](T0013_F1_Verification.md), [report](treasure-coverage/README.md).

- **T0014 — Ability Results UI and Custom Target Dummy** (customer-accepted, squash-merged 2026-11-03 in [PR #34](https://github.com/Zaelious/GorgonBuilder/pull/34), commit `19a26bf`; 851 tests and green GitHub CI). Opt-in damage results, 1–20 enemy dummy, Burst scenario rules, exact Mock prose handling, session preferences, fixed long-popover scrolling and offhand warning suppression. See [verification](T0014_Verification.md).
- **T0001 — Project Foundation** (merged 2026-10-31 via [PR #1](https://github.com/Zaelious/GorgonBuilder/pull/1); squash commit `d38762e17d066909870b54cc7e269bac05fba3f8`).
- **T0002 — Official Game Data Snapshot Pipeline** (merged 2026-10-31 via [PR #3](https://github.com/Zaelious/GorgonBuilder/pull/3); squash commit `cbe635e0afe2f82a117c278a1bd684d1a05a932c`). The v490 pin and 13 raw datasets are committed. See [T0002 verification](T0002_Verification.md).
- **T0003 — Normalize Skills, Advancement Tables, Attributes, and Effects** (merged 2026-10-31 via [PR #4](https://github.com/Zaelious/GorgonBuilder/pull/4); squash commit `74407932fc37a46c5f62ba079b2f6e1a0b831273`). Strict contracts, a pure normalizer and 25 focused tests are in place. See [normalization README](../src/data/normalized/README.md).

- **T0004 — Normalize Abilities and Dynamic Ability Data** (merged 2026-10-31 via [PR #5](https://github.com/Zaelious/GorgonBuilder/pull/5); squash commit `067e57f3227b859b6ffbca92b132cb310196f28b`). Added a pure ability normalizer, typed keyword/dynamic/acquisition contracts and 37 focused tests. See [normalization README](../src/data/normalized/README.md).
- **T0005 — Normalize Items and Treasure System** (merged 2026-10-31 via [PR #6](https://github.com/Zaelious/GorgonBuilder/pull/6); squash commit `3a3d02b865b6b469295b10d4ad6ff3136f5d708d`). Added pure item/TSys normalization, typed item/power/tier/profile contracts, provenance and structured diagnostics, with 42 focused tests. See [normalization README](../src/data/normalized/README.md).
- **T0006 — Generated Dataset, Completeness Checks, and Runtime Repository** (merged 2026-10-31 via [PR #8](https://github.com/Zaelious/GorgonBuilder/pull/8); squash commit `4d29f7abf4056c6013558c5c62dc2c4f3b4f49c4`). Added deterministic compressed generated artifacts, a manifest with completeness and diagnostic checks, and typed indexed runtime lookups, with 37 focused tests. See [runtime repository README](../src/data/repository/README.md).

- **T0007 — Build Domain and Local Persistence** (merged 2026-10-31 via [PR #10](https://github.com/Zaelious/GorgonBuilder/pull/10); squash commit `fa6eb4312e55defe9e4022de9f8e05a596347ccb`). Added BuildDocument schema v1, strict validation/serialization, unique active-skill IDs, local draft/preferences recovery, and debounced autosave (84 focused tests). See [build domain README](../src/core/build/README.md).
- **T0008 — Skill and Ability Planner UI** (merged 2026-11-01 via [PR #12](https://github.com/Zaelious/GorgonBuilder/pull/12); squash commit `dd268dea8e539480f2ec14d237a313165dcb9da3`). Two compact six-slot skill bars, official ability icons/tier selection/facts, title editing, isolated bar-clearing on skill changes and local autosave/recovery; customer hands-on accepted, 345 tests passed. See [app README](../src/app/README.md).
- **T0009 — Equipment Search and Planner** (merged 2026-11-01 via [PR #18](https://github.com/Zaelious/GorgonBuilder/pull/18); squash commit `7cd03eef7aaf4bea7bf79fcb3850bf7d6d03746d`). Customer accepted the revised nine-slot equipment UI, official icon display/fallbacks, exact canonical slot selection, searchable fixed effects and target-level preferences, saved equip/replace/clear and a collapsed Other slots area. See [T0009 verification](T0009_Verification.md).
- **T0009-F1 — Compact Equipment Details and Exclusive Offhand Position** (merged 2026-11-01 via [PR #20](https://github.com/Zaelious/GorgonBuilder/pull/20); squash commit `09257ce95ae7e6e5500d10cdfbf58ace9ad84b75`). Customer accepted removal of duplicate expanded item header and one exclusive offhand position for canonical OffHand/OffHandShield equipment, with explicit legacy conflict resolution. 418 tests, dev/preview Chromium, gzip verification and CI passed. See [verification](T0009_F1_Verification.md).

- **T0010 — Treasure Mod Planner** (merged 2026-11-01 via [PR #22](https://github.com/Zaelious/GorgonBuilder/pull/22); squash commit `385e4b96b52e53d4f8d7db5cc5455a9148ed1ef2`). Customer accepted after multiple UI revisions: compact skill-based power search and staged selection, full readable item stats, Max/90/100 tier previews, Druid+Archery MainHand visibility with profile warnings, per-skill cleanup with Undo and ability-specific Relevant Mods. 513 automated tests pass; Cloudflare and Chromium smoke evidence captured. [Verification report](T0010_Verification.md).

- **T0011 — Character Import Core and Sanitized Fixtures** (customer-accepted, squash-merged 2026-11-02 via [PR #23](https://github.com/Zaelious/GorgonBuilder/pull/23), commit `a197599`). Typed local report parsing, pure APIs, exact known treasure identities, privacy-safe CLI, unresolved reference preservation, and the -1 next-XP fix. [Verification](T0011_Verification.md): 611 tests, private actual-file field-constraint review; reference-resolution counts still need T0011-F1 browser testing.

- **T0011-F1 — Browser Import and My Items Picker** (customer conditionally accepted and squash-merged 2026-11-02 via [PR #24](https://github.com/Zaelious/GorgonBuilder/pull/24), commit `4b84960`). Browser-local CharacterSheet/Storage upload, skill/metadata diagnostics, searchable and filterable concrete My Items inventory, exact source TSys powers/tiers and imbues, manual selection with version-1 imported instance persistence, offhand exclusivity, protected draft handling. [Verification](T0011_F1_Verification.md): 640 passing tests and synthetic dev/preview Chromium smoke at 1440/375/320px, green GitHub CI and Workers Builds. Private customer-export v490 resolution remains an explicit follow-up. **No Spark-roll import**, no CurrentStats comparison.

- **T0008-F1 — Imported Effective Skill Levels and Ability Picker UX** (customer-accepted and squash-merged 2026-11-02 via [PR #27](https://github.com/Zaelious/GorgonBuilder/pull/27), commit `445735e`). Customer-verified CharacterSheet Level already includes BonusLevels and excludes Prodigy. Explicit level repair preserves bars/gear, quick icon × removal is accessible, general picker + supports repeated additions and bar-local duplicate indicators. 714 automated tests, GitHub CI and Cloudflare passed. [Verification](../src/features/skills/verification/T0008-F1.md).
- **T0010-F1 — Shared Equipment Mod Controls and Compact Item Metadata** (customer-accepted and squash-merged 2026-11-02 via [PR #28](https://github.com/Zaelious/GorgonBuilder/pull/28), commit `a1b2d6d`). One shared mod search/settings persists across equipment rows, STATS and warnings appear before collapsed Item details & source, and Clear build resets only the working draft with confirmation. Final cleanup removes duplicated per-item help, retaining one collapsed shared guidance section. 727 tests and final-head GitHub CI/Cloudflare PR-preview checks passed; follow-up Chromium smoke could not launch in the correction environment. [Verification](../src/features/equipment/verification/T0010-F1.md).

- **T0012 — Build Modifier Aggregation Engine** (customer-accepted and squash-merged 2026-11-02 via [PR #29](https://github.com/Zaelious/GorgonBuilder/pull/29), commit `c611f721fe5cfeef3a6ea676f53891416a1595b4`). Source-preserving `aggregateBuildModifiers` handles unique active-skill advancement rewards, fixed equipment, effective edited imported powers, staged candidates, conditional applicability and unsupported warnings. 773 tests / 35 files (46 new), green GitHub CI and Cloudflare preview checks; optional customer browser regression checks passed. Advancement reward summation remains assumed, and unlike in-game behavior, the current editor can still save duplicate skill choices at different levels; T0012 flags and omits their advancement rewards. [Verification](T0012_Verification.md).

- **T0013 — Core Ability Damage Engine** (product-owner accepted for integration and squash-merged 2026-11-02 via [PR #32](https://github.com/Zaelious/GorgonBuilder/pull/32), commit `86c2e34adb4843499eec4d6077595afb62f83e1c`). Pure `calculateAbilityDamage` consumes T0012 aggregation and official ability records; preserves applicability/provenance and original-base Skill Base behavior, with 810 green tests and GitHub CI. Formula stacking/order remain provisional; no UI or Sparks yet; controlled game-math validation deferred until T0014/T0015. See [T0013 verification](T0013_Verification.md).

**Deployment housekeeping completed** via [PR #2](https://github.com/Zaelious/GorgonBuilder/pull/2) (squash commit `9df290379b396f8bb4cc2717e154bbbca577af98`): explicit static-assets `wrangler.jsonc`, Wrangler 4.156.0 and synchronized lockfile, deploy/preview scripts, GitHub CI with Cloudflare dry-run, and deployment instructions.

## T0020 merged; staging acceptance pending

T0019 was squash-merged via PR #53 (`e607a29`) and deployed by the owner to staging, where genuine Google OAuth, username onboarding and private build persistence were confirmed (Discord, the full privacy matrix and CPU/D1 usage remain pending launch checks). **T0020** (account UI, My Builds, save/share, read-only shared builds, copy, profiles) was squash-merged via [PR #54](https://github.com/Zaelious/GorgonBuilder/pull/54) on 2026-12-18 at `aabf40595623d6d1247fc1c3daf804eee9bac327` after architect review and owner authorization to reach staging testing. The reviewed head passed CI and the implementation report records 1,494 tests and 22 local Chromium/Worker/D1 smoke scenarios. The frontend detects the account backend, so production and PR previews retain the guest planner. **Owner-controlled staging deployment from main and actual hosted acceptance remain pending**; no production account deployment is authorized. See [T0020 verification](T0020_Verification.md). T0020-F1 not started.

## T0018 accepted; T0019 implementation under review (historical)

T0018 was accepted and squash-merged via [PR #52](https://github.com/Zaelious/GorgonBuilder/pull/52), commit `5befbb5` (2026-11-07). The merged Worker, D1 migrations, Better Auth 1.7.18 probe and repository contracts are authoritative. T0019 adds runtime OAuth/session/onboarding APIs, native D1 persistence, ownership/privacy controls and a manual approval-controlled staging workflow on `feature/t0019-auth-build-backend`; **not yet accepted or merged**. See [T0019 verification](T0019_Verification.md) and [website-only owner setup](T0019_Owner_Setup.md).

The existing staging D1 is `gorgonbuilder-staging`, `477e9b46-bb96-4eca-a5ed-1ee57185fb2a`. Its configuration is staging-only. Remote migrations, staging deployment, credential setup, live OAuth and Free CPU/usage measurements remain **Not run — owner action required**. Production remains unbound and account APIs fail closed. T0020 UI and T0020-F1 discovery are pending and were not started.

## Ticket Sequence After T0015

T0008-F2, T0013-F2, T0014-F1 and T0015 have been customer-accepted and merged. T0015 verification and the existing preliminary follow-up details remain in [Tickets.md](Tickets.md), [T0015 verification](T0015_Verification.md), and [Known Issues](Known_Issues_And_Followups.md). **T0018 — Cloudflare Workers + D1, Authentication Architecture and Deployment Foundation** was merged via PR #52 ([Issue #46](https://github.com/Zaelious/GorgonBuilder/issues/46)). Product owner approved Cloudflare Workers + D1 and expanded the MVP on 2026-11-06 to include registered accounts, owner-bound saved builds, Public/Unlisted/Private visibility, a personal build library, and Public Search Builds by name/description/author and up to two combat skills. **Planned sequence: T0018 → [T0019 #48](https://github.com/Zaelious/GorgonBuilder/issues/48) → [T0020 #49](https://github.com/Zaelious/GorgonBuilder/issues/49) → [T0020-F1 #50](https://github.com/Zaelious/GorgonBuilder/issues/50) → T0021 release.** T0018 and T0019 are merged; T0020 is merged, awaiting owner-controlled staging deployment and acceptance. T0020-F1 remains unstarted. Product-owner roadmap decisions on 2026-11-06 deferred **both** [T0017 A/B comparison (Issue #45)](https://github.com/Zaelious/GorgonBuilder/issues/45) and [T0016 Character Statistics/Defensive Engine (Issue #43)](https://github.com/Zaelious/GorgonBuilder/issues/43) until **after T0021 release**, with T0016 last. They are **not dependencies of T0018–T0021**, and T0020's shared-build duplication does not depend on A/B. The prior anonymous edit-token-first ownership design is superseded by account/session ownership; temporary guest drafts remain browser-local. [Tickets.md](Tickets.md) holds the revised sequence. The existing browser-local CharacterSheet/Storage and My Items workflow is already sufficient for MVP; CurrentStats deltas and complete character/defensive stat sheets are not required for release. Formula and status confidence remain provisional for unmeasured conditions; no DPS/DoT/pet/threat simulator has been implemented.

## Current Stack

- Vite 8, React 19, strict TypeScript 6
- ESLint 10 with TypeScript rules and core-layer import restrictions
- Vitest 5 with jsdom: 1,272 tests passing at accepted T0015-R1 head (64 files); GitHub CI and Cloudflare preview green. Optional Chromium/Playwright layout, transport and equipment smokes remain applicable.
- Shared CSS variables and responsive baseline styles
- Cloudflare Workers Static Assets plus same-origin Worker API and D1; no Cloudflare Vite plugin. Production has no DB binding.
- T0008 connects T0007's injected local draft/autosave to the actual planner; native D1 remote persistence is implemented in the T0019 review branch

Runtime dependencies: `react`, `react-dom`.  
Development dependencies: `@eslint/js`, `@types/node`, `@types/react`, `@types/react-dom`, `@vitejs/plugin-react`, `eslint`, `globals`, `jsdom`, `typescript`, `typescript-eslint`, `vite`, `vitest`, `better-auth` (exact 1.7.18), `wrangler` (pinned to 4.156.0).

`package.json` requires Node `^22.22.2 || ^24.15.0 || >=26.0.0`; Codex tested with Node 24.19.0.

## Available Scripts

- `npm run data:update` — discover/pin or validate/reuse official raw data
- `npm run data:update -- --check` — validate the pinned raw snapshot offline
- `npm run data:generate` — generate deterministic v490 runtime data artifacts from pinned local input
- `npm run dev` — Vite development server
- `npm run preview` — local Vite preview of a production build
- `npm run lint` — ESLint with zero allowed warnings
- `npm run typecheck` — generate Worker types, then check app/scripts/Worker TypeScript
- `npm run worker:smoke` — temporary native local D1, real Worker APIs and local auth probe
- `npm run worker:dev` — apply local migrations and serve built planner in workerd
- `npm run db:migrate:local` — local D1 migrations only
- `npm test` — one-shot Vitest
- `npm run build` — typecheck + Vite production build
- `npm run deploy` — build and deploy to Cloudflare Workers
- `npm run preview:cloudflare` — build and publish a Cloudflare Preview
- `npx wrangler deploy --dry-run --outdir .wrangler/dry-run` — validate the Cloudflare bundle without deploying

Install dependencies with `npm ci` using the committed lockfile.

## Current Source Tree

```text
src/
├─ app/
│  ├─ App.tsx, planner.css, README.md
│  ├─ editor/                 (inline title, immutable build edits/tests)
│  └─ routes/                 (placeholder)
├─ core/
│  ├─ build/                 (BuildDocument v1, validation, serialization, tests, README)
│  ├─ calculation/           (T0012 pure modifier contracts, mapping registry, aggregator, fixtures and tests)
│  ├─ import/                (T0011 report parsers, fixtures, CLI and tests)
│  ├─ sparks/                (placeholder)
│  └─ validation/            (placeholder)
├─ data/
│  ├─ adapters/              (official-source.ts; progression, ability, and item/TSys normalizers; focused tests)
│  ├─ normalized/            (progression.ts, abilities.ts, items-treasure.ts contracts, README.md)
│  ├─ raw/                   (pinned snapshot + v490 cache)
│  ├─ repository/            (typed contracts, integrity, loader, indexed lookups, tests, README)
│  └─ search/                (pure equipment name/effect/slot/target-level filters)
├─ features/
│  ├─ abilities/             (picker, bars, official icons/facts, equipped Relevant Mods)
│  ├─ comparison/            (placeholder)
│  ├─ equipment/             (nine-slot planner, picker, official icons, tests/browser smoke)
│  ├─ import/                (T0011-F1 browser import, inventory/picker UI and verification tests)
│  ├─ mods/                  (shared equipment-wide mod browser/settings, inline mod editor, equipped STATS, source formatting, tests)
│  ├─ skills/                (compact combat-skill/level controls)
│  └─ sparks/                (placeholder)
├─ generated/
│  └─ game-data/             (three compressed runtime data files + deterministic manifest)
├─ persistence/
│  ├─ local/                 (draft/preferences storage, autosave, tests)
│  └─ remote/                (placeholder)
├─ styles/
│  └─ global.css
├─ test/
│  ├─ App.test.tsx, planner-fixture.ts, planner-layout.smoke.py
│  └─ setup.ts
└─ main.tsx
```

Root application/configuration files include `index.html`, `package.json`, `package-lock.json`, `tsconfig.json`, `eslint.config.js`, `vite.config.ts`, `.gitignore`, and `wrangler.jsonc`.

GitHub CI: `.github/workflows/ci.yml` (npm install, lint, typecheck, test, build, Wrangler dry-run). Deployment instructions: `docs/Cloudflare_Deployment.md`.

## Build/Test Status

**Latest accepted T0012 baseline (2026-11-02):** [PR #29](https://github.com/Zaelious/GorgonBuilder/pull/29) squash-merged as `c611f72`. [Final-head GitHub CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41467911361) and Cloudflare preview/build/deployment passed; 773 tests across 35 files (46 new), pinned v490 check, lint/typecheck/build passed. Customer passed the optional unchanged-planner, import, editable-tier and refresh regression checks. [T0012 verification](T0012_Verification.md) records Psychology/Cow-Unarmed fixture inputs, supported/unsupported effect mappings, and controlled removal/tier-edit deltas. No live formula or CurrentStats reconciliation is claimed; advancement-table summation is assumed. Follow up on same-skill effective-level synchronization and shared parsing grammar.

**Latest accepted T0011-F3 baseline (2026-11-02):** [PR #26](https://github.com/Zaelious/GorgonBuilder/pull/26) squash-merged as `ac16796`. [GitHub CI run #84](https://github.com/Zaelious/GorgonBuilder/actions/runs/41436624581) and Cloudflare Workers Builds passed (679 total tests). Developer-reported 18 synthetic Chromium scenarios at desktop/375/320px included four consecutive equips in one dialog, live Equipped/Unequip, instance twins, cancel/confirm, filter/page/scroll persistence, remount/reimport and individual-slot close/focus. Product owner tested the deployed preview and explicitly authorized merge. Identity detection remains conservative across changed reports, and private report ID/tier resolution counts remain formally unverified. [Verification](T0011_F3_Verification.md).

**Prior accepted T0011-F2 baseline (2026-11-02):** [PR #25](https://github.com/Zaelious/GorgonBuilder/pull/25) squash-merged as `8932f0a`. [GitHub CI run #80](https://github.com/Zaelious/GorgonBuilder/actions/runs/41428572320) and Cloudflare Workers Builds passed, with 660 tests in 30 files, lint/typecheck/build/Cloudflare dry-run and v490 pin check. Synthetic Chromium dev and production-preview smoke at 1440/375/320px showed unified imported and planned Selected/STATS rows, editable imported power/tier, original metadata preservation, refresh and Restore. Deployed remote Chromium smoke was blocked by the implementation environment proxy, and actual private customer-export ID/tier resolution counts are still unverified. Product owner explicitly accepted/authorized merge after browser feedback. [Verification](T0011_F2_Verification.md).

**Prior accepted T0011-F1 baseline (2026-11-02):** [PR #24](https://github.com/Zaelious/GorgonBuilder/pull/24) merged as `4b84960`. [GitHub CI #76](https://github.com/Zaelious/GorgonBuilder/actions/runs/41372543825) and Cloudflare Workers Builds passed with 640 total tests (29 F1 tests). Codex reports Chromium dev and production preview checks at 1440/375/320px with synthetic files; deployed preview was not remotely browser-smoked because of executor network restrictions. Architect reviewed core contracts/instance selection/persistence and found no blocking issue. Customer gave conditional approval after confirming Spark rolls are not inferred. Actual customer-export mapping accuracy and resolved/unresolved counts are still unverified.

**Prior accepted T0011 baseline (2026-11-02):** [PR #23](https://github.com/Zaelious/GorgonBuilder/pull/23) merged as `a197599`. [Actions CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41369780469) and Cloudflare checks passed (611 total, 98 focused import tests). Independent review of two privately supplied real reports against exact field/type constraints had zero errors, including the 47 valid -1 next-XP values. Exact Node v490 ID/tier resolution was not run on the private reports and must be checked through T0011-F1. Customer originals were never committed.

**Prior accepted T0010 baseline (2026-11-01):** [PR #22](https://github.com/Zaelious/GorgonBuilder/pull/22) merged as `385e4b9`. [GitHub Actions CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41361363719) passed lint, typecheck, 513/513 tests in 24 files, production build and Wrangler deploy dry-run; Cloudflare Workers Preview check passed. The implementation agent reported desktop/mobile Chromium dev and production-preview smoke runs; screenshot evidence and risks appear in [T0010 verification](T0010_Verification.md). Exact saved power/tier IDs, 500ms local autosave and the exclusive OffHand behavior remain intact. Profile membership is not proven equipping legality; unvalidated ability-wide effects and inferred attribute display formats remain explicit caveats.


**T0001 Codex-reported verification (2026-10-31):**

- `npm install` — passed
- `npm ci` — passed
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (1 smoke test)
- `npm run build` — passed
- Chromium UI smoke check — passed at 1440×900 and 375×812 without reported runtime/console errors or horizontal overflow

These are implementation-agent test results, not a separate independent execution in this documentation update. PR #1 code and configuration were reviewed before merging.

**Cloudflare configuration CI verification (2026-10-31, [run](https://github.com/Zaelious/GorgonBuilder/actions/runs/41230777053)):** `npm ci`, lint, typecheck, 1 test, build, and `npx wrangler deploy --dry-run` all passed on Node 24. Production deployment on Cloudflare after PR #2 merge should be verified in the Cloudflare dashboard; GitHub CI does not verify the live deployment.

**T0002 acceptance evidence (2026-10-31):** official v490 acquisition, deterministic cache reuse (hashes/bytes/mtimes), fresh pinned rehydration, offline `--check`, lint, typecheck, 69 tests, and production build passed, as reported and documented by Codex. GitHub [PR-head CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41234174663) passed. See [T0002 verification](T0002_Verification.md). The raw-source ingestion code and manifests were reviewed before merge.

**T0003 acceptance evidence (2026-10-31):** Codex reported `npm ci`, offline snapshot validation, focused tests, lint, typecheck, **94 tests across 3 files**, and production build passed. [GitHub Actions PR-head CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41235747019) independently passed lint/typecheck/test/build and Wrangler dry-run. Architect reviewed and merged the four-file PR. The raw pin/acquisition pipeline remains unchanged.

**T0004 acceptance evidence (2026-10-31):** Codex reported `npm ci`, pinned offline snapshot validation, 37 focused tests, lint, strict typecheck, **131 total tests across 4 files**, production build, and `git diff --check` passing. [GitHub Actions PR-head CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41240276925) independently passed lint/typecheck/test/build and Wrangler dry-run. The Cloudflare Workers Builds check also succeeded for PR #5. Architect reviewed the four changed files before squash-merge. Raw data and ingestion scripts were unchanged. The normalizer retains **1,546 source-reference diagnostics** (1,532 `Skill: Unknown`, 14 missing effect-keyword memberships), which must remain visible through T0006.

**T0005 acceptance evidence (2026-10-31):** Codex reported pinned offline snapshot validation, **42 focused tests**, lint, strict typecheck, **173 total tests across 5 files**, production build, and whitespace checks passing. [GitHub Actions PR-head CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41241709925) independently passed dependency installation, lint, typecheck, tests, build, and Wrangler dry-run. Cloudflare preview build/deployment succeeded for PR #6. Architect reviewed the scoped four-file PR and squash-merged it. T0005 adds **96 diagnostics** (6 unresolved `Skill: Unknown` references; 90 unsupported `AnySkill` selectors); the existing **1,546 T0004 diagnostics** remain distinct and must be carried through T0006. `NormalizedItem.level` is explicitly the published `CraftingTargetLevel`, **not** a validated equip-level requirement; 500 equipment records lack it.

**T0006 acceptance evidence (2026-10-31):** Codex reported offline v490 validation, two byte-identical data generations, **37 focused tests**, lint, typecheck, **210 total tests**, production build and whitespace checks passing. [GitHub Actions CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41245038034) independently passed dependency installation, lint, typecheck, tests, build and Wrangler dry-run; Cloudflare Workers Builds also succeeded. Architect reviewed, recorded acceptance, and squash-merged [PR #8](https://github.com/Zaelious/GorgonBuilder/pull/8). The generated manifest reports 1,546 T0004 and 96 T0005 diagnostics, keeping their category, identity, and source path. Three compressed data files total **3,269,457 bytes**; decoded JSON is **72,009,523 bytes** before runtime indexing. Their loading is lazy; browser heap/latency should be measured when planner UI first uses the dataset in T0008/T0009. See [runtime repository README](../src/data/repository/README.md).

**T0007 acceptance evidence (2026-10-31):** Codex reported **84 focused tests**, lint, typecheck, **294 total tests across 10 files**, production build, and whitespace checks passing. [GitHub Actions CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41246601530) independently passed installation, lint, typecheck, tests, build, and Wrangler dry-run; Cloudflare's PR #10 preview build/deployment succeeded. Architect reviewed the nine-file implementation, recorded acceptance, and squash-merged [PR #10](https://github.com/Zaelious/GorgonBuilder/pull/10). Draft and preferences live at `gorgonbuilder.current-draft` and `gorgonbuilder.preferences`. Unsupported saved schema versions are protected from overwrite, and malformed/unavailable storage falls back with explicit status. T0008 will connect the editor to the existing autosave lifecycle; no UI was added by T0007.

**T0008 acceptance evidence (2026-11-01):** [PR #12](https://github.com/Zaelious/GorgonBuilder/pull/12) received customer hands-on acceptance after revisions; the compact desktop section measures **212 CSS px** with 80/81 px rows and 48 px icons. Codex reported **345 tests across 11 files** (50 focused editor/UI tests), pinned-data checks, lint, typecheck, build, Wrangler dry-run, and responsive Chromium smoke tests. [Final-head CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41297214856) and Cloudflare preview checks succeeded at `b6f90ad`; architect reviewed and squash-merged it at `dd268dea`. Official ability normalization now adds exact published IconID and optional SpecialInfo for display; source/provenance/integrity remain verified. Initial unthrottled desktop heap observations: **195–239 MB**. See [app README](../src/app/README.md). T0014's proposed optional Respect Skill Level picker mode is future work, not implemented in T0008.

**KI-0008 acceptance evidence (2026-11-01):** [PR #16](https://github.com/Zaelious/GorgonBuilder/pull/16) fixed Vite dev/preview gzip transport for the three generated assets while preserving the T0006 integrity contract, generated files, and loader. Codex verified compressed manifest byte counts and hashes in real Chromium for both serving modes, corruption/retry of each file, normal planner flows, and reported byte-identical production output; **352 total tests across 12 files** passed, including seven new transport tests. [PR-head GitHub Actions CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41319056007) and Cloudflare Workers preview build checks passed. Architect reviewed all seven changed files and squash-merged it at `b9b75f286d460c706f127b895bf1bb7ae4ff69eb`. The live deployed Cloudflare runtime was not independently verified. See [KI-0008 verification](KI-0008_Verification.md). T0009 is unblocked.

**T0009-F1 acceptance evidence (2026-11-01):** [PR #20](https://github.com/Zaelious/GorgonBuilder/pull/20) at reviewed head `d90cbcd` passed all **418 tests**, lint, typecheck, pinned-data check, production build, Wrangler dry-run and Codex real Chromium dev/preview desktop/mobile and gzip-integrity checks. GitHub CI and Cloudflare build both passed. Customer accepted, architect reviewed, and PR #20 squash-merged as `09257ce`. Expanded details no longer repeat the summary icon/name; `OffHand` and `OffHandShield` are distinct official item categories but one mutually exclusive player loadout position. Legacy multiple-offhand drafts are preserved until explicit confirmed resolution. See [verification](T0009_F1_Verification.md) and resolved KI-0011.\n\n**T0009 acceptance evidence (2026-11-01):** [PR #18](https://github.com/Zaelious/GorgonBuilder/pull/18) at `6bbe60f` passed pinned source validation, regenerated v490 artifact integrity, **408 tests**, lint, typecheck, build, Wrangler dry-run and Codex's Chromium dev/preview equipment and gzip checks. [GitHub CI](https://github.com/Zaelious/GorgonBuilder/actions/runs/41326379167) and the Cloudflare preview build passed. After the customer accepted the revised UI, architect reviewed and squash-merged PR #18 at `7cd03ee`. Nine primary rows, official `IconId` for all 3,078 equipment definitions, default-on unknown targets, exact OffHand/OffHandShield semantics and protected autosave are implemented. No treasure-mod or Spark editing yet; optional backdrop-click dismissal is tracked separately as KI-0010. See [verification report](T0009_Verification.md).

**Cloudflare PR preview warning:** Workers Builds checks failed on PRs #2, #3 and #4 despite successful GitHub CI; PR #5 and PR #6 Cloudflare checks passed. KI-0006 remains tracked until preview-build reliability is confirmed across branches. See [deployment troubleshooting](Cloudflare_Deployment.md).

## Hosting and Previews

- Production URL: https://gorgonbuilder.zbailouz7.workers.dev
- Production branch: `main` (Cloudflare Workers Builds connected to GitHub)
- Cloudflare dashboard commands: build `npm run build`, deploy `npx wrangler deploy`, preview `npx wrangler preview`
- `wrangler.jsonc` serves `./dist` with single-page-app fallback.
- Cloudflare Preview Builds were confirmed working for PR #12; production deployment should still be checked independently in the dashboard.
- The Worker API is asset-first outside `/api/*`; see the T0018 ADR and T0019 verification for backend isolation.

## Game Data

**Committed on `main`:** the official Project Gorgon v490 raw snapshot (13 datasets, 39,162,208 dataset bytes), versioned official index, and SHA-256/count/provenance manifests under `src/data/raw/`. Acquisition is a development command; the frontend never fetches live data. T0003 implements React-independent normalization of 188 skills, 588 advancement tables, 2,189 attributes, and 23,282 effects in `src/data/adapters/normalize-progression.ts` and `src/data/normalized/progression.ts`. Advancement references resolve by official table names (e.g. `Balanced` to `3_Balanced`); reward values and unknown fields remain uninterpreted, and unresolved attribute links are reported in `integrityIssues`. The existing source adapter and snapshot workflow remain in `src/data/adapters/official-source.ts` and `scripts/`. The initial cache is committed for offline reproducibility; future upgrades must be explicit. T0004 also implements `normalizeAbilities` in `src/data/adapters/normalize-abilities.ts` and its typed contracts in `src/data/normalized/abilities.ts`. The v490 pin yields **5,972 abilities, 26 keyword rules, 2 global dynamic DoTs, 4 global dynamic special values, 4,063 acquisition records**, plus **1,757 embedded DoTs** and **1,823 embedded special values**. Official IDs, Level versus explicit Rank, damage/timing/targeting fields, raw records, and provenance remain distinct. Upgrade/prerequisite/timer/acquisition links resolve; conditional applicability and combat semantics are not inferred. Callers must verify input hashes. **1,546 unresolved source references** are retained for T0006, not silently repaired. See [normalization README](../src/data/normalized/README.md). T0005 adds `normalizeItemsTreasure` in `src/data/adapters/normalize-items-treasure.ts`, with typed contracts in `src/data/normalized/items-treasure.ts`: **3,078 equipment records**, **8,131 other item IDs explicitly accounted for**, **8,460 fixed-effect descriptions**, **1,947 treasure powers**, **45,634 power-owned tiers**, **40 TSys profiles**, **8,649 profile-to-power memberships**, and **10,068 acquisition records**. All **2,578 item-to-profile** and **8,649 profile-to-power** references resolve. Its **96 structured diagnostics** preserve unresolved versus uninterpreted source meanings. `level` means published `CraftingTargetLevel` (518 equipment records at 90+; 500 without a published target level), not a proven equipping requirement. Profile membership is not final mod eligibility, and effect descriptions are not numeric modifiers. See [normalization README](../src/data/normalized/README.md). T0006 implements generated runtime artifacts, unified typed lookups, and broader completeness checks, preserving T0004 and T0005 diagnostics.

Official data ingestion/normalization is implemented through T0002–T0006, including advancement tables, dynamic ability data, TSys profiles, completeness checks, and the indexed runtime repository. `npm run data:generate` writes `src/generated/game-data/{progression,abilities,itemsTreasure}.json.gz` plus `manifest.json`; the loader verifies compressed hashes and provides indexed official-ID lookups without importing raw snapshots into the UI.

## Character Import Research

Feasibility was established from supplied Project Gorgon JSON reports.

- CharacterSheet can expose skills, known abilities, `CurrentStats`, and character metadata.
- Storage can expose real item instances and exact TSys powers/tiers.
- `IsInInventory` is not definitive equipped status.
- The report export timestamp determines snapshot freshness; an older example export does not make the report format intrinsically stale.

Character import is not yet implemented.

## Known Issues

See `docs/Known_Issues_And_Followups.md`. T0004/T0005 source diagnostics remain visible in generated data. KI-0007's approved target-level search semantics are implemented in T0009, and KI-0008 is resolved. Continue monitoring KI-0009 browser memory/load and optional KI-0010 backdrop usability. Historical Cloudflare build failures are retained under KI-0006 despite PR #12's successful preview.

## Documentation Rule

After each merged implementation ticket, update this file with:

- completed tickets and next ticket
- relevant source structure and dependencies
- available scripts and build/test status
- known issues and material architecture changes
