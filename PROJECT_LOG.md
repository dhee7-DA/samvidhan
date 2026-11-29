# SAMVIDHAN — Project Activity & File Log

> Persistent, auto-synced ledger of every step, file, and commit in the **Samvidhan (Indian Constitution)** project.
> Run `npm run log:update` (or `npm run log:update -- --step "Summary of work"`) to keep this log synchronized.

## Project Snapshot

<!-- AUTO:SNAPSHOT:START -->
| Metric | Value |
| :--- | :--- |
| **Last Log Sync** | 2026-11-29 14:55:29 (+05:30) |
| **Repository** | https://github.com/dhee7-DA/samvidhan.git |
| **Branch / HEAD** | `main` @ `9f98ad9` (2026-11-29T13:46:55+05:30) |
| **Total Commits** | 155 |
| **Total Files Indexed** | 399 (398 tracked, 1 new untracked) |
| **Working Tree** | 1 pending change(s) |
<!-- AUTO:SNAPSHOT:END -->

---

## Step-by-Step Activity Log

<!-- AUTO:STEPS:START -->

### [2026-11-29 14:55:29 (+05:30)] Add wrangler.jsonc for Cloudflare Workers static asset deployment (DONE)
- **Details:** Added wrangler.jsonc pointing assets.directory to ./dist with single-page-application fallback so Cloudflare Workers deploys directly after npm run build.
- **Files Touched (1):** `?? wrangler.jsonc`
- **Git HEAD:** `main` @ `9f98ad9`

### [2026-11-29 13:46:24 (+05:30)] Ensure fresh visitors start at 0% CRI in readinessIndexService (DONE)
- **Details:** Removed baseline 15+3 points for untouched parts in computeConstitutionalReadinessReport so new visitors start at 0% CRI across all 25 parts; verified 0% CRI, 0m study time, 0 saved articles, and 0-day streak in fresh Playwright browser plus npm run build.
- **Files Touched (3):** `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/context/ThemeContext.tsx`, `M src/services/readinessIndexService.ts`
- **Git HEAD:** `main` @ `6bc64ad`

### [2026-11-29 13:39:48 (+05:30)] Zero out remaining starter bookmarks and workout streak for fresh visitors (DONE)
- **Details:** Cleared default ['Art 21', 'Art 32', 'Art 368'] bookmarks in ThemeContext.tsx and default 1-day workout streak in DailyConstitutionalWorkout.tsx so every new visitor starts at 0; verified npm run build and clean-storage browser check.
- **Files Touched (2):** `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/context/ThemeContext.tsx`
- **Git HEAD:** `main` @ `6bc64ad`

### [2026-11-29 13:05:42 (+05:30)] Fix mobile (390px) layout polish across ThemeSelector, DailyWorkout, StudyTime & PreambleSVG (DONE)
- **Details:** Fixed ThemeSelector left-edge clipping on mobile using fixed inset-x-3 positioning, added flex-wrap gap to DailyConstitutionalWorkout games header and PreambleArchitectureSVG badge, added z-10 pill backing to StudyTelemetryCard avg label, and enabled horizontal scroll on PreambleArchitectureSVG at <640px; verified npm run build and 390x844 mobile browser check.
- **Files Touched (4):** `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/components/Common/EditorialMotionCards.tsx`, `M src/components/Layout/ThemeSelector.tsx`, `M src/components/VectorDiagrams/PreambleArchitectureSVG.tsx`
- **Git HEAD:** `main` @ `102e41a`

### [2026-11-29 03:11:48 (+05:30)] Add Bitcount Single, Patrick Hand, and Alata fonts (6 fonts total) (DONE)
- **Details:** Added Google Fonts import in index.html, extended FontMode in constitution.ts, added [data-font] CSS variables in index.css, and added live font previews in ThemeSelector.tsx; verified npm run build.
- **Files Touched (4):** `M index.html`, `M src/components/Layout/ThemeSelector.tsx`, `M src/index.css`, `M src/types/constitution.ts`
- **Git HEAD:** `main` @ `b1c3ef9`

### [2026-11-29 03:03:40 (+05:30)] Add 6 new dark and light mono themes (12 presets total) (DONE)
- **Details:** Added Mono Amber, Mono Violet, Mono Cobalt (Dark) and Mono Slate, Mono Sage, Mono Rose (Light) in index.css, constitution.ts, and ThemeSelector.tsx with scrollable preset list and light-mode surface/grid rules; verified npm run build.
- **Files Touched (3):** `M src/components/Layout/ThemeSelector.tsx`, `M src/index.css`, `M src/types/constitution.ts`
- **Git HEAD:** `main` @ `b1c3ef9`

### [2026-11-28 21:01:33 (+05:30)] Pre-deploy audit: zero out initial user stats & remove orphaned Three.js files (DONE)
- **Details:** Zeroed initial studyActivityService & judicialCareerService defaults so new users start at 0m/0d streak, updated Focus Timer badge to '8 Rhythms', removed unused vendor-three chunk and orphaned ThreeBurningCandle/ThreeSandHourglass/FloatingFocusCandle files; verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (7):** `D src/components/Common/FloatingFocusCandle.tsx`, `D src/components/Common/ThreeBurningCandle.tsx`, `D src/components/Common/ThreeSandHourglass.tsx`, `M src/data/navigationData.tsx`, `M src/services/judicialCareerService.ts`, `M src/services/studyActivityService.ts`, `M vite.config.ts`
- **Git HEAD:** `main` @ `4922dd0`

### [2026-11-28 15:21:05 (+05:30)] Add 5 UI micro-animations from @nitishkmrk, @emilkowalski & @benjitaylor across Articles, Vault & Mistakes (DONE)
- **Details:** Created MicroInteractions.tsx (RadialMasteryCheckButton, ConfidenceDotPicker, MorphingNotePill, MultiStateProgressButton, SmoothListRow) and wired into ArticlesMasterView, ProgressVaultModal, and MistakesNotebookView; verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (4):** `M src/components/Common/ProgressVaultModal.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/MistakesNotebookView.tsx`, `?? src/components/Common/MicroInteractions.tsx`
- **Git HEAD:** `main` @ `8db2378`

### [2026-11-28 14:23:17 (+05:30)] Add hover HeaderFocusPopover & remove redundant lower-right floating widget (DONE)
- **Details:** Created HeaderFocusPopover.tsx with hover-triggered full Focus Timer controls, presets, 8-rhythm picker, and Study Telemetry; removed FloatingFocusCandle from App.tsx; verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (3):** `M src/App.tsx`, `M src/components/Layout/Header.tsx`, `?? src/components/Layout/HeaderFocusPopover.tsx`
- **Git HEAD:** `main` @ `c7444b5`

### [2026-11-28 13:59:03 (+05:30)] Implement @guanmo_ai-inspired 8-rhythm 7x7 Dot-Matrix Focus Studio, Header Pill & Floating Pill (DONE)
- **Details:** Created DotMatrixPulse.tsx with 8 selectable rhythms (Ember, Pulse, Diamond, Orbit, Perimeter, Arrow, Wave, Glider) + synchronized ShimmerLabel; integrated into FocusTimerView, Header beside SAMVIDHAN, and FloatingFocusCandle corner pill; verified npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors) and npm run build.
- **Files Touched (6):** `M src/components/Common/FloatingFocusCandle.tsx`, `M src/components/Layout/Header.tsx`, `M src/components/Views/FocusTimerView.tsx`, `M src/context/FocusTimerContext.tsx`, `M src/index.css`, `?? src/components/Common/DotMatrixPulse.tsx`
- **Git HEAD:** `main` @ `fa4d58c`

### [2026-11-28 13:09:19 (+05:30)] Make 3D Sand Hourglass & Header Candle smaller and firmly fixed (DONE)
- **Details:** Reduced ThreeSandHourglass to 64x64px compact / 195-220px full view with fixed position/angle, reduced Header candle to 28x28px with fixed position, increased smoke_check lazy timeout to 25s, and verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (4):** `M scripts/smoke_check.py`, `M src/components/Common/ThreeBurningCandle.tsx`, `M src/components/Common/ThreeSandHourglass.tsx`, `M src/components/Layout/Header.tsx`
- **Git HEAD:** `main` @ `2b50f8f`

### [2026-11-28 12:53:23 (+05:30)] Use 4-pillar 3D Sand Hourglass in FocusTimerView & move mini 3D candle to Header beside SAMVIDHAN (DONE)
- **Details:** Upgraded ThreeSandHourglass with 4 brass pillars, double-tiered walnut plinths, and radial glow for FocusTimerView; added headerMini (36x36px) mode to ThreeBurningCandle and placed it beside SAMVIDHAN in Header.tsx; verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (4):** `M src/components/Common/ThreeBurningCandle.tsx`, `M src/components/Common/ThreeSandHourglass.tsx`, `M src/components/Layout/Header.tsx`, `M src/components/Views/FocusTimerView.tsx`
- **Git HEAD:** `main` @ `3a7133b`

### [2026-11-28 12:27:40 (+05:30)] Replace floating corner candle with 3D Three.js Sand Hourglass & add slow wax drips/puddle (DONE)
- **Details:** Created ThreeSandHourglass.tsx (brass & wood frame, blown glass bulbs, draining top sand, growing bottom mound, trickling stream & particles, zero clipping), swapped FloatingFocusCandle to render it at bottom-7 right-1.5, and verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (3):** `M src/components/Common/FloatingFocusCandle.tsx`, `M src/components/Common/ThreeBurningCandle.tsx`, `?? src/components/Common/ThreeSandHourglass.tsx`
- **Git HEAD:** `main` @ `bb726be`

### [2026-11-28 02:56:19 (+05:30)] Add 1-inch floating lower-right Three.js focus candle pop-up synced across all study views (DONE)
- **Details:** Created FocusTimerContext, added compact mode to ThreeBurningCandle, added FloatingFocusCandle (~96x96px 1-inch corner widget with Play/Pause, Maximize, Minimize), and verified npm run build + npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (5):** `M src/App.tsx`, `M src/components/Common/ThreeBurningCandle.tsx`, `M src/components/Views/FocusTimerView.tsx`, `?? src/components/Common/FloatingFocusCandle.tsx`, `?? src/context/FocusTimerContext.tsx`
- **Git HEAD:** `main` @ `14299dd`

### [2026-11-28 02:45:11 (+05:30)] Add Three.js Focus Timer & Pomodoro with Animated Burning Candle, Flames & Fumes (DONE)
- **Details:** Installed three and @types/three (lazy vendor-three chunk in vite.config.ts). Built src/components/Common/ThreeBurningCandle.tsx (melting wax pillar, multi-layered flickering volumetric flames, dynamic PointLight, and 72-particle rising smoke/fumes) and src/components/Views/FocusTimerView.tsx (Pomodoro 25m, Deep Focus 50m, Short Break 5m, Stopwatch, presets, chime, and live Study Telemetry sync). Wired into navigationData.tsx, App.tsx, and scripts/smoke_check.py. Verified with npm run build and npm run test:smoke (5 split-screen + 35 desktop routes, 0 errors).
- **Files Touched (8):** `M package-lock.json`, `M package.json`, `M scripts/smoke_check.py`, `M src/App.tsx`, `M src/data/navigationData.tsx`, `M vite.config.ts`, `?? src/components/Common/ThreeBurningCandle.tsx`, `?? src/components/Views/FocusTimerView.tsx`
- **Git HEAD:** `main` @ `fda46bc`

### [2026-11-28 02:29:02 (+05:30)] Add Frontend Design System, Themes, Fonts & Motion Specs to README.md (DONE)
- **Details:** Documented exact Google Fonts (Geist, Geist Mono, JetBrains Mono, Newsreader), 6 CSS variable themes (default, ink, carbon, paper, chalk, pink), spring presets, and all reusable Editorial Motion primitives in README.md.
- **Files Touched (1):** `M README.md`
- **Git HEAD:** `main` @ `507a55a`

### [2026-11-28 02:27:00 (+05:30)] Document Full Architecture & BNSS/BNS/BSA Replication Playbook in README.md (DONE)
- **Details:** Replaced default Vite template README.md with complete SAMVIDHAN inventory, directory architecture, verification workflow, and 8-rule replication blueprint for future BNSS, BNS, and BSA projects. Synced PROJECT_LOG.md.
- **Files Touched (1):** `M README.md`
- **Git HEAD:** `main` @ `d6b9ff6`

### [2026-11-27 23:15:12 (+05:30)] Make 25 Parts Article Cards Collapsible Tiles with Jump-to-Practice (DONE)
- **Details:** Converted article cards in TopicDetailView.tsx into compact collapsible tiles (collapsed by default with 1-line summary preview, Expand All / Collapse All toggle, and Jump to Practice ↓ smooth-scroll button). Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (1):** `M src/components/Views/TopicDetailView.tsx`
- **Git HEAD:** `main` @ `7bbd76a`

### [2026-11-27 22:22:48 (+05:30)] Add Assertion & Reasoning Questions to Chapter Comprehension Lab (DONE)
- **Details:** Added 4 Part-grounded UPSC/Judiciary-style Assertion (A) / Reason (R) questions per Constitutional Part in src/components/Common/ChapterComprehensionLab.tsx. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (1):** `M src/components/Common/ChapterComprehensionLab.tsx`
- **Git HEAD:** `main` @ `d71f1fd`

### [2026-11-27 21:15:17 (+05:30)] Add Chapter Comprehension, Fill-in-the-Blanks & True/False Lab after Case Studies (DONE)
- **Details:** Created src/components/Common/ChapterComprehensionLab.tsx (chapter-grounded Reading Passage + Comprehension MCQs, interactive Fill-in-the-Blanks with hints & live validation, and True/False quick check) and mounted it right below the 200 Part-Wise Case Studies in TopicDetailView.tsx. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (2):** `M src/components/Views/TopicDetailView.tsx`, `?? src/components/Common/ChapterComprehensionLab.tsx`
- **Git HEAD:** `main` @ `5c4ca12`

### [2026-11-27 16:22:50 (+05:30)] Fix Stale Count Labels and Migrate Dark-Only Classes to Theme Variables (DONE)
- **Details:** Updated stale 100/126 count labels to exact 118 Landmark Cases and 125 Mains questions across OverviewDashboard, LandmarkCasesView, StudyBootcampView, and SearchModal. Migrated 418 hardcoded dark-only neutral/zinc Tailwind classes to semantic CSS theme variables (--bg-surface, --bg-base, --text-primary, --border-subtle) across MajoritiesLabView, NegativeMarkingSimulatorView, ReadinessIndexView, DeadlinesMatrixView, ChiefJusticeBenchSimulator, and ConstitutionBenchMootSimulator. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (10):** `M src/components/Common/SearchModal.tsx`, `M src/components/Views/Arcade/ChiefJusticeBenchSimulator.tsx`, `M src/components/Views/Arcade/ConstitutionBenchMootSimulator.tsx`, `M src/components/Views/DeadlinesMatrixView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/MajoritiesLabView.tsx`, `M src/components/Views/NegativeMarkingSimulatorView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/ReadinessIndexView.tsx`, `M src/components/Views/StudyBootcampView.tsx`
- **Git HEAD:** `main` @ `dbf046c`

### [2026-11-27 15:51:12 (+05:30)] Roll out EditorialHoverCard, SlidingSegmentedControl, Live Study Heartbeat & Clean Inline Headers App-Wide (DONE)
- **Details:** Added EditorialHoverCard with cursor-aware spotlight glow (.editorial-spotlight) and 60s active study heartbeat in App.tsx. Upgraded mode/filter switchers to SlidingSegmentedControl across SchedulesView, ConstitutionalBodiesView, WritsEmergencyMatrixView, DeadlinesMatrixView, StudyBootcampView, QuizMasteryView (plus stacked depth), ReadinessIndexView, and JudgmentWritingLabView. Simplified DailyConstitutionalWorkout Day/Streak headers to clean inline text. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (12):** `M src/App.tsx`, `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/components/Common/EditorialMotionCards.tsx`, `M src/components/Views/ConstitutionalBodiesView.tsx`, `M src/components/Views/DeadlinesMatrixView.tsx`, `M src/components/Views/JudgmentWritingLabView.tsx`, `M src/components/Views/QuizMasteryView.tsx`, `M src/components/Views/ReadinessIndexView.tsx`, `M src/components/Views/SchedulesView.tsx`, `M src/components/Views/StudyBootcampView.tsx`, `M src/components/Views/WritsEmergencyMatrixView.tsx`, `M src/index.css`
- **Git HEAD:** `main` @ `78d0908`

### [2026-11-27 01:39:04 (+05:30)] Implement Editorial Motion Cards, Study Telemetry, Streak Matrix & Up-Next Queue (DONE)
- **Details:** Added src/services/studyActivityService.ts and src/components/Common/EditorialMotionCards.tsx (SlidingSegmentedControl, StudyTelemetryCard with Day/Week/Month interactive bar chart, StreakMatrixCard 30-day dot grid, UpNextHeroQueue with spring promotion). Wired into OverviewDashboard, ArticlesMasterView, TopicDetailView (25 Parts), LandmarkCasesView, and FlashcardsView (tactile card stack depth). Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (7):** `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/FlashcardsView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/TopicDetailView.tsx`, `?? src/components/Common/EditorialMotionCards.tsx`, `?? src/services/studyActivityService.ts`
- **Git HEAD:** `main` @ `f896449`

### [2026-11-27 00:45:51 (+05:30)] Fix 25 Parts responsive alignment and SVG vector-node hover flicker (DONE)
- **Details:** Added w-full and responsive lg:w-72 xl:w-80 sidebar sizing in TopicDetailView.tsx, and removed CSS transform overrides from .vector-node:hover/:active in src/index.css so SVG <g transform> nodes glow smoothly without jumping or flickering. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (2):** `M src/components/Views/TopicDetailView.tsx`, `M src/index.css`
- **Git HEAD:** `main` @ `c87eb51`

### [2026-11-27 00:32:39 (+05:30)] Fix responsive SVG scaling across VectorDiagrams on split-screen viewports (DONE)
- **Details:** Removed 32 fixed min-w-[700px..850px] constraints from <svg> elements across src/components/VectorDiagrams/*.tsx so all constitutional diagrams scale proportionally with w-full h-auto inside their viewBox. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (28):** `M src/components/VectorDiagrams/AmendmentPipelineSVG.tsx`, `M src/components/VectorDiagrams/Article21EvolutionSVG.tsx`, `M src/components/VectorDiagrams/AsymmetricFederalismSVG.tsx`, `M src/components/VectorDiagrams/BasicStructureEvolutionSVG.tsx`, `M src/components/VectorDiagrams/CivilServicesSafeguardsSVG.tsx`, `M src/components/VectorDiagrams/ConstitutionalBlueprintEngineSVG.tsx`, `M src/components/VectorDiagrams/CriminalConstitutionalPipelineSVG.tsx`, `M src/components/VectorDiagrams/DPSPvsFRHarmonySVG.tsx`, `M src/components/VectorDiagrams/ElectoralArchitectureSVG.tsx`, `M src/components/VectorDiagrams/EmergencyMatrixSVG.tsx`, `M src/components/VectorDiagrams/ExecutiveClemencyArchitectureSVG.tsx`, `M src/components/VectorDiagrams/FederalRelationsSVG.tsx`, `M src/components/VectorDiagrams/FundamentalRightsFunnelSVG.tsx`, `M src/components/VectorDiagrams/GSTCouncilFiscalSVG.tsx`, `M src/components/VectorDiagrams/GovernorAssentOrdinanceSVG.tsx`, `M src/components/VectorDiagrams/LegislativePassageSVG.tsx`, `M src/components/VectorDiagrams/LocalSelfGovernmentSVG.tsx`, `M src/components/VectorDiagrams/MajoritiesThresholdSVG.tsx`, `M src/components/VectorDiagrams/ParliamentaryHouseProceduresSVG.tsx`, `M src/components/VectorDiagrams/PreambleArchitectureSVG.tsx`, `M src/components/VectorDiagrams/PrecedentLineageSVG.tsx`, `M src/components/VectorDiagrams/PresidentElectoralImpeachmentSVG.tsx`, `M src/components/VectorDiagrams/ReservationEvolutionSVG.tsx`, `M src/components/VectorDiagrams/SchedulesGenealogySVG.tsx`, `M src/components/VectorDiagrams/SeparationOfPowersSVG.tsx`, `M src/components/VectorDiagrams/SupremeCourtJurisdictionSVG.tsx`, `M src/components/VectorDiagrams/TerritoryCitizenshipFlowSVG.tsx`, `M src/components/VectorDiagrams/WritsMatrixSVG.tsx`
- **Git HEAD:** `main` @ `2d653a6`

### [2026-11-26 21:12:37 (+05:30)] Add 200 Case Studies per Constitutional Part (5,200 Total across all Parts) (DONE)
- **Details:** Added scripts/generate_part_case_studies.py generating 200 Part-grounded case studies for every Part in CONSTITUTION_PARTS (26 Parts x 200 = 5,200 Case Studies in public/data/part-case-studies/*.json). Added lazy JSON loader, 25-case batch jumper, interactive MCQs, and IRAC model answer/rubric reveal in TopicDetailView.tsx. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (3):** `M src/components/Views/TopicDetailView.tsx`, `?? public/data/part-case-studies/`, `?? scripts/generate_part_case_studies.py`
- **Git HEAD:** `main` @ `957f8a4`

### [2026-11-26 20:53:27 (+05:30)] Add 200 Case Studies per Chapter (3,000 Total) via Lazy JSON Packs (DONE)
- **Details:** Added scripts/generate_case_studies.py and generated 190 chapter-grounded comprehension case studies per day into public/data/case-studies/day1.json..day15.json (2,850 new + 150 core = 3,000 total Case Studies across Days 1-15). Wired lazy per-day JSON fetch and 25-case batch pagination in StudyBootcampView.tsx. Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (3):** `M src/components/Views/StudyBootcampView.tsx`, `?? public/data/`, `?? scripts/generate_case_studies.py`
- **Git HEAD:** `main` @ `0eb89c2`

### [2026-11-26 14:05:24 (+05:30)] Expand Practice Decks, Judiciary Bench Problems, and Memory Shortcuts (DONE)
- **Details:** Expanded quizData.ts (8->48, 6x, covering all 26 previously uncovered Bare Act articles), judgmentLabData.ts (5->13 Judicial Services Mains bench problems), trapBusterData.ts (20->100, 5x), ultraViresSwipeData.ts (20->100, 5x), articleBlitzData.ts (29->133 unique, 4.6x), and fastTrackHacksData.ts (8->22 Mnemonic Engines & 10->25 Rapid Reflex Drills). Verified with npm run build and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (6):** `M src/data/articleBlitzData.ts`, `M src/data/fastTrackHacksData.ts`, `M src/data/judgmentLabData.ts`, `M src/data/quizData.ts`, `M src/data/trapBusterData.ts`, `M src/data/ultraViresSwipeData.ts`
- **Git HEAD:** `main` @ `be9957e`

### [2026-11-26 13:30:33 (+05:30)] Add Judiciary POV Landmark Cases, Constitution Bench Clashes, and Constitutional Judgment Labs (DONE)
- **Details:** Added Radhey Shyam v. Chhabi Nath & Prabir Purkayastha (2024) to caseLawsDetailedData.ts; added 3 Constitution Bench overruling clashes to precedentClashesData.ts; added 2 Judicial Services Mains bench problems to judgmentLabData.ts. Verified with npm run build (tsc -b && vite build) and npm run test:smoke (5 split-screen + 34 desktop routes, 0 errors).
- **Files Touched (3):** `M src/data/caseLawsDetailedData.ts`, `M src/data/judgmentLabData.ts`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `5a91b93`

### [2026-11-26 13:13:34 (+05:30)] Extend premium spring animations across Header, Articles 1-395, Flashcards 3D flip, Readiness, Doctrines, and Landmark Cases (DONE)
- **Details:** Refined viewTransitionVariants, added bouncy bookmark badge in Header, layoutId pill glides in ArticlesMasterView/DoctrinesHubView/LandmarkCasesView, 3D spring card flip in FlashcardsView, and staggered grid + animated modal in ReadinessIndexView; npm run build and 39-check npm run test:smoke passed with 0 errors.
- **Files Touched (7):** `M src/components/Layout/Header.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/DoctrinesHubView.tsx`, `M src/components/Views/FlashcardsView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/ReadinessIndexView.tsx`, `M src/lib/motionTokens.ts`
- **Git HEAD:** `main` @ `f697564`

### [2026-11-26 12:34:43 (+05:30)] Add animated ConstitutionalWatermark motifs app-wide, sync Odyssey into Vault, add bilingual Revision Sheets, and upgrade PWA offline caching (DONE)
- **Details:** Added ConstitutionalWatermark (chakra, scales, pillar, scroll, rotunda) across App shell and section banners, synced Odyssey stars and Readiness drills into ProgressVault, added EN+Hindi toggle to PrintableRevisionView, and upgraded public/sw.js + manifest.json; npm run build passed.
- **Files Touched (14):** `M public/manifest.json`, `M public/sw.js`, `M scripts/smoke_check.py`, `M src/App.tsx`, `M src/components/Common/ProgressVaultModal.tsx`, `M src/components/Views/ArcadeHubView.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/PrecedentLineageView.tsx`, `M src/components/Views/PrintableRevisionView.tsx`, `M src/components/Views/ReadinessIndexView.tsx`, `M src/components/Views/VisualLabView.tsx`, `M src/services/progressVaultService.ts`, `?? src/components/Common/ConstitutionalWatermark.tsx`
- **Git HEAD:** `main` @ `d52bceb`

### [2026-11-26 12:08:26 (+05:30)] Add closed-loop Fix Weakest Part targeted remediation in Readiness Index (DONE)
- **Details:** Upgraded generateWeakestLinkDrill(report, focusPartId) for Part-specific 3-stage drills and Part-aware trap clauses; added 1-click Fix -> action on 25-Part heatmap cards plus Fix This Part, SRS Flashcards, Bare Act & Hindi, and Part Guide deep-dive controls; npm run build + 39-check npm run test:smoke passed with 0 errors.
- **Files Touched (2):** `M src/components/Views/ReadinessIndexView.tsx`, `M src/services/readinessIndexService.ts`
- **Git HEAD:** `main` @ `f993edf`

### [2026-11-26 10:46:24 (+05:30)] Code-split bootcamp chunks via Rolldown and add 39-check Playwright smoke suite (DONE)
- **Details:** Split 4.7MB bootcamp-core into 6 chunks under 831KB with zero Vite warnings, fixed duplicate mainsBatch5 React key, and added npm run test:smoke (5 split-screen 860x760 + 34 desktop 1366x860 checks, all passing with 0 console errors).
- **Files Touched (4):** `M package.json`, `M src/data/mains/mainsBatch5.ts`, `M vite.config.ts`, `?? scripts/smoke_check.py`
- **Git HEAD:** `main` @ `8a3a645`

### [2026-11-26 00:25:33 (+05:30)] Add spring animations, fix split-screen right overflow, and add easy Hindi meanings for all 505 articles (DONE)
- **Details:** Installed motion 14.14.0, added centralized motionTokens/springs, AnimatePresence view/modal/card transitions, layoutId indicators, fixed Articles 1-395 header/toolbar wrapping on narrow panes, and added hindiArticleMeanings covering 505/505 articles in Bare Act and ELI5; tsc -b && vite build + Playwright 860px & 1366px checks passed with 0 errors.
- **Files Touched (29):** `M package-lock.json`, `M package.json`, `M src/App.tsx`, `M src/components/Common/GlobalDictionaryModal.tsx`, `M src/components/Common/ProgressVaultModal.tsx`, `M src/components/Common/SearchModal.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Layout/ThemeSelector.tsx`, `M src/components/VectorDiagrams/ConstitutionalBlueprintEngineSVG.tsx`, `M src/components/Views/AmendmentsView.tsx`, `M src/components/Views/Arcade/CareerBadgesModal.tsx`, `M src/components/Views/Arcade/CurriculumOdysseyGame.tsx`, `M src/components/Views/ArcadeHubView.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/ConceptWebGraphView.tsx`, `M src/components/Views/ConstitutionalBodiesView.tsx`, `M src/components/Views/DoctrinesHubView.tsx`, `M src/components/Views/FederalRelationsView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/PrecedentLineageView.tsx`, `M src/components/Views/TopicDetailView.tsx`, `M src/components/Views/VisualLabView.tsx`, `M src/components/Views/WritsEmergencyMatrixView.tsx`, `M src/index.css`, `M src/services/bareActService.ts`, `?? src/data/hindiArticleMeanings.ts`, `?? src/data/hindiMeanings/`, `?? src/lib/`
- **Git HEAD:** `main` @ `9d5f7c9`

### [2026-11-25 21:38:49 (+05:30)] Add Samvidhan Odyssey curriculum-planned 4-round memory campaign game (DONE)
- **Details:** Added CurriculumOdysseyGame (study plan presets, daily chapter pacing ETA, custom chapter checkboxes, 12-chapter interactive SVG roadmap, 4-round memory mission: Pair Flip Grid, Bare-Act Clause Cloze, Sequence Lock, Boss Guard) powered by 12-chapter curriculumOdysseyData. Wired into ArcadeHubView (14 Games), Career XP/Badges (judicialCareerService), and Navigation. Verified via npm run build and full Ch 1 browser playthrough with 0 console errors.
- **Files Touched (5):** `M src/components/Views/ArcadeHubView.tsx`, `M src/data/navigationData.tsx`, `M src/services/judicialCareerService.ts`, `?? src/components/Views/Arcade/CurriculumOdysseyGame.tsx`, `?? src/data/curriculumOdysseyData.ts`
- **Git HEAD:** `main` @ `7e1bea1`

### [2026-11-25 21:19:28 (+05:30)] Scale Visual Law Lab from 27 to 100 interactive constitutional SVGs (DONE)
- **Details:** Built ConstitutionalBlueprintEngineSVG supporting 6 interactive vector topologies (flowchart, hub-spoke, balance-beam, pyramid-hierarchy, matrix-split, cycle-sequence) and authored 73 new constitutional blueprints across all 5 tracks (20 per track = 100 total). Updated VisualLabView with #01-#100 indexing and navigationData badge to 100 SVGs. Verified via tsc/vite build and live browser checks across all 6 topologies.
- **Files Touched (9):** `M src/components/Views/VisualLabView.tsx`, `M src/data/navigationData.tsx`, `?? src/components/VectorDiagrams/ConstitutionalBlueprintEngineSVG.tsx`, `?? src/data/blueprintsTrack1Rights.ts`, `?? src/data/blueprintsTrack2ExecParl.ts`, `?? src/data/blueprintsTrack3Judiciary.ts`, `?? src/data/blueprintsTrack4Federal.ts`, `?? src/data/blueprintsTrack5Bodies.ts`, `?? src/data/visualBlueprintsTypes.ts`
- **Git HEAD:** `main` @ `ec161ca`

### [2026-11-25 14:00:07 (+05:30)] Expand Visual Law Lab to 27 SVG explainers and fix/polish Constitutional Knowledge Graphs (DONE)
- **Details:** Created 10 interactive constitutional SVG diagrams across FR, DPSP, President/Governor, SC/HC, Parliament, Reservation, Panchayats, Hemicycle Majorities, and Territory/Citizenship; fixed Concept Web single-click jump bug, coordinate pan/zoom math, filter bar squishing, docked Dossier layout, and light-theme contrast; added synchronized SVG precedent evolution flow to Precedent Trees; fixed 390px header clipping. Verified via tsc/vite build and localhost browser suite.
- **Files Touched (17):** `M src/components/Layout/Header.tsx`, `M src/components/Views/ConceptWebGraphView.tsx`, `M src/components/Views/PrecedentLineageView.tsx`, `M src/components/Views/VisualLabView.tsx`, `M src/context/ThemeContext.tsx`, `M src/data/conceptWebData.ts`, `M src/data/navigationData.tsx`, `?? src/components/VectorDiagrams/DPSPvsFRHarmonySVG.tsx`, `?? src/components/VectorDiagrams/FundamentalRightsFunnelSVG.tsx`, `?? src/components/VectorDiagrams/GovernorAssentOrdinanceSVG.tsx`, `?? src/components/VectorDiagrams/LocalSelfGovernmentSVG.tsx`, `?? src/components/VectorDiagrams/MajoritiesThresholdSVG.tsx`, `?? src/components/VectorDiagrams/ParliamentaryHouseProceduresSVG.tsx`, `?? src/components/VectorDiagrams/PresidentElectoralImpeachmentSVG.tsx`, `?? src/components/VectorDiagrams/ReservationEvolutionSVG.tsx`, `?? src/components/VectorDiagrams/SupremeCourtJurisdictionSVG.tsx`, `?? src/components/VectorDiagrams/TerritoryCitizenshipFlowSVG.tsx`
- **Git HEAD:** `main` @ `7818b65`

### [2026-11-25 13:08:04 (+05:30)] Reorganize Left Workbench Menu into 5 progressive study tracks with distinct icons and zero truncation (DONE)
- **Details:** Updated navigationData.tsx and Sidebar.tsx: restructured 34 modules into 5 logical tracks (Start & Core with Bootcamp & Readiness at top, Bare Act & Law, Cases & Reference, Prelims & Arcade, Mains & Print); replaced duplicate icons so every collapsed tile is distinct; widened split-screen rail to 208px with concise labels achieving zero ellipsis truncation; restored activeTabRef scrollIntoView auto-scroll. Verified tsc -b && npm run build passed and live browser checks at 770x900.
- **Files Touched (2):** `M src/components/Layout/Sidebar.tsx`, `M src/data/navigationData.tsx`
- **Git HEAD:** `main` @ `2d26b6d`

### [2026-11-25 12:55:40 (+05:30)] Enable Categorized Left Sidebar Rail at split-screen widths (768px+) and refine Bento grid breakpoints (DONE)
- **Details:** Shifted Left Workbench Rail breakpoint from xl (1280px) to md (768px) across App.tsx, Header.tsx, and Sidebar.tsx so split-screen browser panes display a 192px left sidebar rail (collapsible to 64px via the header toggle) with secondary badges hidden below xl to preserve clean labels. Tuned OverviewDashboard.tsx and DailyConstitutionalWorkout.tsx grids for sidebar-aware split-screen framing. Verified tsc -b && npm run build passed and live browser checks at 770x900.
- **Files Touched (5):** `M src/App.tsx`, `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/components/Layout/Header.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`
- **Git HEAD:** `main` @ `d16ebbd`

### [2026-11-25 12:45:27 (+05:30)] Modernize UI shell with categorized Workbench Rail, Study Bento Overview & Command Palette (DONE)
- **Details:** Created Git revert checkpoint (checkpoint-pre-ui-redesign / backup-pre-ui-redesign on 733568c). Replaced 33-tab horizontal scroll strip with collapsible categorized Desktop Left Rail (navigationData.tsx, Sidebar.tsx, ThemeContext.tsx); upgraded Header.tsx to 56px frosted bar with 40x40 hit targets; added Workspace quick-jump switching to SearchModal (Cmd+K); redesigned OverviewDashboard.tsx into a first-viewport Study Bento with Master Standing telemetry and hairline Ashoka Chakra SVG watermark; purged remaining amber/rainbow styling in DailyConstitutionalWorkout.tsx, PreambleArchitectureSVG.tsx, index.css, and quiet App.tsx colophon footer. Verified npx tsc -b && npm run build passed and live browser checks at 1440x900 and 770x900.
- **Files Touched (11):** `M src/App.tsx`, `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/components/Common/SearchModal.tsx`, `M src/components/Layout/Header.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Layout/ThemeSelector.tsx`, `M src/components/VectorDiagrams/PreambleArchitectureSVG.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/context/ThemeContext.tsx`, `M src/index.css`, `?? src/data/navigationData.tsx`
- **Git HEAD:** `main` @ `733568c`

### [2026-11-25 00:26:04 (+05:30)] Build Diagnostic Readiness Dashboard with Syllabus Pillars, Prelims Risk Profile & 15-Minute Weakest Link Drill (DONE)
- **Details:** Implemented Option 2: 1) 10-block Syllabus Pillars matrix with UPSC yield weights and key themes; 2) Prelims Risk Appetite & Negative Marking Calibration Engine simulating net marks, -0.66 penalty drag, and cutoff clearance margins with interactive sliders; 3) 15-Minute Weakest-Link Daily Workout Engine featuring a 3-stage interactive modal (5 MCQs, Landmark Precedent Ratio matching, and Trap Statement spotter with +150 XP and +5% statutory recovery boost); 4) Complete editorial monochrome minimalist polish with zero amber gradients. Verified with npx tsc -b (0 errors) and npm run build passed.
- **Files Touched (2):** `M src/components/Views/ReadinessIndexView.tsx`, `M src/services/readinessIndexService.ts`
- **Git HEAD:** `main` @ `1c6aefb`

### [2026-11-24 23:52:42 (+05:30)] Complete arcade-wide purge of yellow gradients and amber CTAs in favor of editorial monochrome (DONE)
- **Details:** Refactored all 14 arcade components (Constitutional Connections, Ultra Vires Swipe, Chrono Timeline, Seventh Schedule Sort, Career Badges, LexSamvidhan, Article Blitz, Writs Emergency Room, Trap Buster, Chief Justice Bench, Constitutional Escape Room, Constituent Assembly RPG, Moot Simulator, and Arcade Hub) to eliminate loud yellow gradients and bright amber buttons, adopting a disciplined monochrome aesthetic (bg-zinc-100 text-zinc-950 CTAs, neutral zinc borders, subtle dark elevation, and disciplined semantic indicators for intra/ultra vires). Verified 0 amber color classes remain, npx tsc -b passed with 0 errors, and npm run build passed.
- **Files Touched (14):** `M src/components/Views/Arcade/ArticleBlitzGame.tsx`, `M src/components/Views/Arcade/CareerBadgesModal.tsx`, `M src/components/Views/Arcade/ChiefJusticeBenchSimulator.tsx`, `M src/components/Views/Arcade/ChronoTimelineGame.tsx`, `M src/components/Views/Arcade/ConstituentAssemblyRPG.tsx`, `M src/components/Views/Arcade/ConstitutionBenchMootSimulator.tsx`, `M src/components/Views/Arcade/ConstitutionalConnectionsGame.tsx`, `M src/components/Views/Arcade/ConstitutionalEscapeRoom.tsx`, `M src/components/Views/Arcade/LexSamvidhanMysteryGame.tsx`, `M src/components/Views/Arcade/SeventhScheduleSortGame.tsx`, `M src/components/Views/Arcade/TrapBusterGame.tsx`, `M src/components/Views/Arcade/UltraViresSwipeGame.tsx`, `M src/components/Views/Arcade/WritsEmergencyRoom.tsx`, `M src/components/Views/ArcadeHubView.tsx`
- **Git HEAD:** `main` @ `65aac87`

### [2026-11-24 23:09:44 (+05:30)] Add ChronoTimeline and 7th Schedule Speed Sorter memory games (DONE)
- **Details:** Created ChronoTimeline interactive precedent and amendment chronological ordering game and 7th Schedule 3-bucket speed sorter with keyboard shortcuts and trap explanations. Integrated both into ArcadeHub navigation with zero emojis, compact layouts, audio feedback, and judicial career awards.
- **Files Touched (6):** `M src/components/Views/ArcadeHubView.tsx`, `M src/services/judicialCareerService.ts`, `?? src/components/Views/Arcade/ChronoTimelineGame.tsx`, `?? src/components/Views/Arcade/SeventhScheduleSortGame.tsx`, `?? src/data/chronoTimelineData.ts`, `?? src/data/seventhScheduleSortData.ts`
- **Git HEAD:** `main` @ `3da36ab`

### [2026-11-23 12:03:41 (+05:30)] Purge all emojis across Arcade views and compress scorecard and 4x4 tiles into minimalist design (DONE)
- **Details:** Completely stripped emojis (lightning bolt, judicial emblems, colored square level emojis, locks, sirens) across ArcadeHubView, UltraViresSwipeGame, ConstitutionalConnectionsGame, LexSamvidhanMysteryGame, ConstitutionalEscapeRoom, and CareerBadgesModal. Replaced oversized bulky metric tiles in Ultra Vires completed screen with compact minimalist metric chips (py-2 px-1.5) and scaled down Connections 16-tiles to min-h-[38px]/[42px] with clean [L1] badge tags.
- **Files Touched (10):** `M src/components/Views/Arcade/CareerBadgesModal.tsx`, `M src/components/Views/Arcade/ChiefJusticeBenchSimulator.tsx`, `M src/components/Views/Arcade/ConstituentAssemblyRPG.tsx`, `M src/components/Views/Arcade/ConstitutionBenchMootSimulator.tsx`, `M src/components/Views/Arcade/ConstitutionalConnectionsGame.tsx`, `M src/components/Views/Arcade/ConstitutionalEscapeRoom.tsx`, `M src/components/Views/Arcade/LexSamvidhanMysteryGame.tsx`, `M src/components/Views/Arcade/TrapBusterGame.tsx`, `M src/components/Views/Arcade/UltraViresSwipeGame.tsx`, `M src/components/Views/ArcadeHubView.tsx`
- **Git HEAD:** `main` @ `2c1134d`

### [2026-11-23 11:37:15 (+05:30)] Streamline Arcade UI to minimalist aesthetic with small tiles and quiet tabs (DONE)
- **Details:** Redesigned ArcadeHubView into an ultra-compact single-row Judicial Career header and quiet pill tabs with zero loud NEW badges. Scaled down Connections 4x4 tiles to min-h-[44px]/[50px] with clean borders and subtle selection chips. Streamlined Ultra Vires 60s into a compact situation card and sleek buttons, removing redundant stacked header cards and eliminating color noise.
- **Files Touched (3):** `M src/components/Views/Arcade/ConstitutionalConnectionsGame.tsx`, `M src/components/Views/Arcade/UltraViresSwipeGame.tsx`, `M src/components/Views/ArcadeHubView.tsx`
- **Git HEAD:** `main` @ `cfec2e4`

### [2026-11-23 11:16:56 (+05:30)] Refine Constitutional Connections tiles and Ultra Vires cards for compact aesthetic styling (DONE)
- **Details:** Redesigned Constitutional Connections 4x4 tiles from oversized 112px blocks to compact, sleek, aesthetic tiles (min-h-[58px]/[66px]) with elegant amber gradient active selection, soft backdrop-blur solved category banners with level badges, and refined controls. Scaled down Ultra Vires briefing card, directional pills, and Start 60s Swipe button to polished, proportional dimensions. Visually verified on browser subagent and passed production build.
- **Files Touched (2):** `M src/components/Views/Arcade/ConstitutionalConnectionsGame.tsx`, `M src/components/Views/Arcade/UltraViresSwipeGame.tsx`
- **Git HEAD:** `main` @ `d72bea9`

### [2026-11-23 10:12:28 (+05:30)] Add Constitutional Connections 4x4 Grid and Ultra Vires 60s Swipe Drill for Quick Daily Concept Mastery (DONE)
- **Details:** Built 2 high-yield daily concept mastery engines: 1. Constitutional Connections (4x4 category grid puzzle with daily date-seeded and practice modes, 4 difficulty tiers yellow/green/blue/purple, 4 lives, mistake tracking, horizontal resolved category banners, and shareable emoji grid); 2. Ultra Vires 60-Second Swipe Drill (rapid-fire classification of executive/statutory actions as Intra Vires vs Ultra Vires with 60s countdown, Web Audio playTick and sounds, streak multiplier combos, 1-line ratio feedback, and missed trap review drawer). Integrated both into DailyConstitutionalWorkout trifecta launcher strip, OverviewDashboard quick launches, and Judicial Career progression badges. Visually verified on browser subagent and passed production build.
- **Files Touched (9):** `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/components/Views/ArcadeHubView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/services/arcadeAudioService.ts`, `M src/services/judicialCareerService.ts`, `?? src/components/Views/Arcade/ConstitutionalConnectionsGame.tsx`, `?? src/components/Views/Arcade/UltraViresSwipeGame.tsx`, `?? src/data/constitutionalConnectionsData.ts`, `?? src/data/ultraViresSwipeData.ts`
- **Git HEAD:** `main` @ `326e167`

### [2026-11-22 23:07:51 (+05:30)] Add Socratic Constitutional Cross-Examiner (Deep Dive Tutor) (DONE)
- **Details:** Built and verified interactive dialectical reasoning engine with 6 paradox tracks: Basic Structure & Constituent Power (Minerva Mills), Due Process Subterfuge (Maneka Gandhi & Puttaswamy), Governor Pocket Veto (State of Punjab 2023), Sub-Classification in SC/ST Quotas (Davinder Singh 2024), Collegium vs Executive Primacy (NJAC 2015), and Legislative Bribery vs Parliamentary Immunity (Sita Soren 2024). Features Socratic Depth Meter (30% to 100%), Fallacy Detector alerts, distinguished jurist personas (H.M. Seervai, Nani Palkhivala, CJI Chandrachud), 15-mark Mains answer blueprints, audio cues, and career XP/badges.
- **Files Touched (6):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/services/judicialCareerService.ts`, `?? src/components/Views/SocraticTutorView.tsx`, `?? src/data/socraticTutorData.ts`
- **Git HEAD:** `main` @ `1f02703`

### [2026-11-22 21:05:19 (+05:30)] Add 3 Master Gamified Engines: 5-Judge Constitution Bench Moot Showdown, Constituent Assembly 1946 RPG, and LexSamvidhan Daily Deduction Game (DONE)
- **Details:** Delivered complete 4-game master gamified constitutional learning suite: 1. Vault of Article 368 Escape Room; 2. 5-Judge Constitution Bench Moot Showdown (3 dossiers, 5 judge archetypes, argument card deck, 15s interlocutory challenge, majority decrees); 3. Constituent Assembly 1946-49 RPG (10 monumental Central Hall crises, tri-pillar gauges for Liberty/Federalism/Executive, authentic CAD quotes, adoption ceremony, Mains answer cheat sheet); 4. LexSamvidhan Daily Mystery Article deduction game (6 tries, 5 evaluation columns, direction arrows, 3 progressive clues, Wordle-style share grid, practice vault). Full browser testing verified with zero compilation errors.
- **Files Touched (8):** `M src/components/Views/ArcadeHubView.tsx`, `M src/services/judicialCareerService.ts`, `?? src/components/Views/Arcade/ConstituentAssemblyRPG.tsx`, `?? src/components/Views/Arcade/ConstitutionBenchMootSimulator.tsx`, `?? src/components/Views/Arcade/LexSamvidhanMysteryGame.tsx`, `?? src/data/constituentAssemblyRpgData.ts`, `?? src/data/lexSamvidhanData.ts`, `?? src/data/mootCourtData.ts`
- **Git HEAD:** `main` @ `01f8d5d`

### [2026-11-22 20:33:21 (+05:30)] Add Game 1: The Constitutional Escape Room (Vault of Article 368) (DONE)
- **Details:** Built escapeRoomData.ts with 4 subterranean chambers (Majority Dials, Golden Triangle Circuit, Emergency Override Keypad, and Overruled Precedents Graveyard). Created ConstitutionalEscapeRoom.tsx integrated with Judicial Career XP and badges. Added Master Vault Locksmith badge and full visual verification across all chambers to escape victory.
- **Files Touched (4):** `M src/components/Views/ArcadeHubView.tsx`, `M src/services/judicialCareerService.ts`, `?? src/components/Views/Arcade/ConstitutionalEscapeRoom.tsx`, `?? src/data/escapeRoomData.ts`
- **Git HEAD:** `main` @ `59d7a9d`

### [2026-11-22 19:39:06 (+05:30)] Expand Exam Trends Vault with State-Specific Judicial Papers (Bihar, Rajasthan, and Madhya Pradesh) (DONE)
- **Details:** Added BJS, RJS, and MPCJ profiles, 10-year pillar recurrence heatmaps (2014-2024), and authentic past-year questions covering both Prelims MCQs and Mains IRAC blueprints. Verified across all 7 state and national exam frameworks with successful production build and browser visual tests.
- **Files Touched (2):** `M src/components/Views/PyqVaultView.tsx`, `M src/data/examTrendsData.ts`
- **Git HEAD:** `main` @ `1c87fc9`

### [2026-11-22 18:20:09 (+05:30)] Add Exam-Specific 10-Year Trend Analysis and PYQ Target Drill (DONE)
- **Details:** Created examTrendsData.ts with UPSC, DJS, UP PCS-J, and CLAT profiles, 10-year pillar heatmaps (2014-2024), trend velocities, and authentic PYQ registry. Upgraded PyqVaultView.tsx with default 10-Year Trends tab, interactive Prelims +2/-0.66 marking drill, live scorecards, and Mains model answer expansions. Full production build and browser visual verification passed.
- **Files Touched (4):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/PyqVaultView.tsx`, `?? src/data/examTrendsData.ts`
- **Git HEAD:** `main` @ `d504081`

### [2026-11-22 16:36:11 (+05:30)] Add Side-by-Side Model Diff, Commissions Vault, Hook Generator, UPSC Printable Booklet, and Strict Sprint Mode (DONE)
- **Details:** Created commissionsData.ts and introConclusionHooksData.ts. Added Side-by-Side benchmark diff with missing gold dust insertion, ready-to-cite commissions vault, opening/closing hook generator, authentic UPSC/Judicial printable answer booklet with window.print(), and strict exam sprint mode with hard lock. Full tsc and build verified.
- **Files Touched (3):** `M src/components/Views/MainsAnswerWritingLabView.tsx`, `?? src/data/commissionsData.ts`, `?? src/data/introConclusionHooksData.ts`
- **Git HEAD:** `main` @ `4594a72`

### [2026-11-22 15:31:26 (+05:30)] Add Batch 5 (25 High-Yield Questions) and Revamp Mains Writing Lab into 125-Question IRAC & Rubric Evaluation Suite (DONE)
- **Details:** Created mainsBatch5.ts adding 25 recent Constitution Bench and UPSC GS-2 questions. Upgraded MainsAnswerWritingLabView.tsx with 125-question search/filters, 4-step IRAC blueprints, examiner trap alerts, full model answers, live timer, and automated rubric scoring engine with article/citation audits. tsc and build verified.
- **Files Touched (4):** `M src/components/Views/MainsAnswerWritingLabView.tsx`, `M src/data/mainsQuestionsData.ts`, `M src/types/mainsQuestionTypes.ts`, `?? src/data/mains/mainsBatch5.ts`
- **Git HEAD:** `main` @ `3d89178`

### [2026-11-22 14:37:49 (+05:30)] Add Majorities Lab, Deadlines Matrix, 50-Q Negative Marking Simulator, and Expand 35+ Article Exam Intel (DONE)
- **Details:** Built Majorities & Quorum Lab with 7 majority mathematical threshold calculator, Constitutional Deadlines Matrix with 18 high-yield limits, 50-Question UPSC/Judicial Negative Marking Simulator (+2/-0.66), and expanded Article Exam Intel to Arts 13, 15, 16, 22, 25, 26, 30, 44, 51A, 54, 61, 74, 75, 111, 124, 136, 142, 143, 200, 213, 239AA, 262, 279A, 311, 365. Full tsc and production build verified.
- **Files Touched (11):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/ArticleExamIntelTab.tsx`, `M src/data/articleExamIntelData.ts`, `?? src/components/Views/DeadlinesMatrixView.tsx`, `?? src/components/Views/MajoritiesLabView.tsx`, `?? src/components/Views/NegativeMarkingSimulatorView.tsx`, `?? src/data/deadlinesData.ts`, `?? src/data/majoritiesData.ts`, `?? src/data/moreArticleExamIntelData.ts`, `?? src/data/negativeMarkingSimulatorData.ts`
- **Git HEAD:** `main` @ `ea98297`

### [2026-11-22 13:33:23 (+05:30)] Deploy Writs & Emergency War Room, 7th Schedule Relations Lab, and Top 25 Exam Amendments (DONE)
- **Details:** Built WritsEmergencyMatrixView, FederalRelationsView, highYieldAmendmentsData with speed drills, emergency comparison matrix, 5 Parliament Gateways, Repugnancy flowchart, and integrated sidebar and deep-links. Verified via tsc -b, npm run build, and live browser automation.
- **Files Touched (9):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/AmendmentsView.tsx`, `M src/components/Views/ArticleExamIntelTab.tsx`, `?? src/components/Views/FederalRelationsView.tsx`, `?? src/components/Views/WritsEmergencyMatrixView.tsx`, `?? src/data/federalRelationsData.ts`, `?? src/data/highYieldAmendmentsData.ts`, `?? src/data/writsEmergencyMatrixData.ts`
- **Git HEAD:** `main` @ `4aacf53`

### [2026-11-22 12:21:15 (+05:30)] Commit 7dd169f: add Exam PYQs & Traps tab and Constitutional vs Statutory Bodies Matrix Lab (DONE)
- **Details:** Final log sync for commit 7dd169f
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `7dd169f`

### [2026-11-22 12:20:25 (+05:30)] Add Exam PYQs & Traps tab and Constitutional vs Statutory Bodies Matrix Lab (DONE)
- **Details:** Created articleExamIntelData.ts with Prelims traps, interactive MCQs, and Mains IRAC blueprints; created ArticleExamIntelTab.tsx integrated into Bare Act Clause Explorer; created constitutionalBodiesData.ts and ConstitutionalBodiesView.tsx covering 15 constitutional and statutory authorities with Appointment, Removal, Tenure, and Post-Retirement bars; passed TypeScript build and verified in browser subagent.
- **Files Touched (7):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `?? src/components/Views/ArticleExamIntelTab.tsx`, `?? src/components/Views/ConstitutionalBodiesView.tsx`, `?? src/data/articleExamIntelData.ts`, `?? src/data/constitutionalBodiesData.ts`
- **Git HEAD:** `main` @ `e4d5718`

### [2026-11-21 22:47:01 (+05:30)] Add comprehensive 395 Articles Mastery Lab with Memory Wall, Active Recall Drills and Symmetry Gym (DONE)
- **Details:** Created ArticleMasteryLab.tsx and articleMasteryService.ts. Features: (1) 395 Articles Interactive Memory Wall with live color-coded mastery tracking across all 22 parts and 505 cataloged articles; (2) Three Active Recall Drills (Article to Subject, Subject to Article reverse search, and +89/+90 Symmetry rule); (3) High-yield superstar cluster filtering; (4) Memory pegs and speed hacks integration; (5) The +89/+90 Symmetry Gym with interactive converter and 23-pair master reference table; (6) Seamless integration into ArticlesMasterView top tabs and Sidebar.
- **Files Touched (5):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `?? src/components/Views/ArticleMastery/`, `?? src/services/articleMasteryService.ts`
- **Git HEAD:** `main` @ `525b7c3`

### [2026-11-21 21:11:19 (+05:30)] Complete Precedent Clash 100 landmark battles milestone (DONE)
- **Details:** Added Battles 81 to 100 covering K.M. Nanavati, Kehar Singh, Epuru Sudhakar, Shatrughan Chauhan, Danial Latifi, NALSA, Deepika Singh, Aruna Shanbaug, Good Samaritan, Destruction of Public Property, Bharat Kumar, Mirzapur Cattle Ban, V.C. Shukla, High Court Bar Association Allahabad Asian Resurfacing Overruling, Third Judges Case 1998, Vinod Dua, Supriyo Marriage Equality, Constitutional Grand Arch Gopalan to Puttaswamy, R. Rajagopal Auto Shankar, and Gian Kaur. Precedent Clash Arena now features exactly 100 verified landmark battles.
- **Files Touched (2):** `M src/components/Layout/Sidebar.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `e44d926`

### [2026-11-21 20:59:22 (+05:30)] Expand Precedent Clash to 80 landmark battles (DONE)
- **Details:** Added Battles 61 to 80 covering Mafatlal Industries, SBP & Co, Pradeep Kumar Biswas, BALCO, PUCL NOTA, ADR Voter Right to Know, Hussainara Khatoon, Suk Das Legal Aid, Tulsiram Patel, Ajay Hasia, E.P. Royappa, Nilabati Behera, PUCL Telephone Tapping, Bijoe Emmanuel, Ismail Faruqui, Janhit Abhiyan EWS, Babita Puniya, Subramanian Swamy, S.G. Vombatkere Sedition, and State of WB v CPDR.
- **Files Touched (2):** `M src/components/Layout/Sidebar.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `bf05f7d`

### [2026-11-21 20:48:53 (+05:30)] Expand Precedent Clash to 60 landmark battles (DONE)
- **Details:** Added Battles 41 to 60 covering Minerva Mills, Waman Rao, Unni Krishnan, Independent Thought, Shreya Singhal, Romesh Thappar, Bennett Coleman, D.K. Basu, Prem Shankar Shukla, Olga Tellis, Bandhua Mukti Morcha, M.C. Mehta Absolute Liability, Vellore Citizens, Vishaka, Gita Hariharan, Sarbananda Sonowal, Aadhaar Sec 57, Lily Thomas, Public Interest Foundation, and Golak Nath.
- **Files Touched (2):** `M src/components/Layout/Sidebar.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `f0a81f6`

### [2026-11-21 16:23:55 (+05:30)] Add Batch 2 (Battles 26-40) and thematic pillar ribbon to Precedent Clash (DONE)
- **Details:** Expanded arena to 40 verified battles with L. Chandra Kumar, Krishna Kumar Singh, Rupa Ashok Hurra, SCBA, Selvi, Stamp Act 7-J reference, Cox and Kings, Sushila Aggarwal, TMA Pai, PA Inamdar, Pramati Trust, Aveek Sarkar, BCCI, Karunanidhi, and Bachan Singh. Added 6-pillar category filter ribbon.
- **Files Touched (3):** `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/PrecedentClashView.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `5f5af69`

### [2026-11-21 15:59:51 (+05:30)] Expand Precedent Clash to 25 verified landmark battles (DONE)
- **Details:** Added Indra Sawhney (1992, 9-J), R.C. Cooper (1970, 11-J), P. Ramachandra Rao (2002, 7-J), Jarnail Singh (2018, 5-J), and Jallikattu Bench (2023, 5-J). Verified live in browser with 0 errors.
- **Files Touched (3):** `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/PrecedentClashView.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `c24f272`

### [2026-11-21 15:36:28 (+05:30)] Add 5 historic 9-Judge and 7-Judge overrulings to Precedent Clash (DONE)
- **Details:** Expanded arena to 20 landmark battles by adding Second Judges (1993, 9-J), ADM Jabalpur Burial in Puttaswamy (2017, 9-J), S.R. Bommai (1994, 9-J), I.R. Coelho (2007, 9-J), and Bengal Immunity (1955, 7-J). Verified live in browser with 0 errors.
- **Files Touched (2):** `M src/components/Layout/Sidebar.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `2c37176`

### [2026-11-21 15:03:16 (+05:30)] Add 5 landmark battles to Precedent Clash and wire dynamic filters (DONE)
- **Details:** Expanded arena from 10 to 15 battles with ADR Electoral Bonds (2024), Shayara Bano (2017), Sabarimala (2018), NJAC (2015), and Subhash Desai (2023). Added 5-Judge Overruling filter, shortName pill tags, and verified live in browser.
- **Files Touched (3):** `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/PrecedentClashView.tsx`, `M src/data/precedentClashesData.ts`
- **Git HEAD:** `main` @ `5294c7c`

### [2026-11-21 14:44:11 (+05:30)] Optimize Precedent Clash layout density and eliminate vertical whitespace (DONE)
- **Details:** Replaced 420px hero card with high-density cockpit toolbar and horizontal battle pill carousel; converted duel arena to responsive side-by-side md:grid-cols-2 layout; verified live visual rendering via browser verifier.
- **Files Touched (2):** `M src/components/Views/PrecedentClashView.tsx`, `M src/components/Views/PrecedentDuelArena.tsx`
- **Git HEAD:** `main` @ `d32e8e2`

### [2026-11-21 13:56:41 (+05:30)] Refine UI harmony across Precedent Clash, Speed Hacks, Arcade, and Spotlight Search (DONE)
- **Details:** Eliminated gradient fog and glowing blobs in PrecedentClashView and PrecedentDuelArena, upgraded SearchModal with / shortcut, arrow-key navigation, and universal deep links, standardized segmented navigation in FastTrackMasteryView and ArcadeHubView, verified live with 0 console errors.
- **Files Touched (5):** `M src/components/Common/SearchModal.tsx`, `M src/components/Views/ArcadeHubView.tsx`, `M src/components/Views/FastTrackMasteryView.tsx`, `M src/components/Views/PrecedentClashView.tsx`, `M src/components/Views/PrecedentDuelArena.tsx`
- **Git HEAD:** `main` @ `003e2d2`

### [2026-11-21 13:15:22 (+05:30)] Add interactive deep-linking & node click-to-open across Knowledge Graphs and Precedent Trees (DONE)
- **Details:** Implemented bidirectional cross-module navigation between Knowledge Graph nodes and Articles Master, Landmark Cases, Doctrines Hub, and Amendments views via custom events and synced localStorage; added on-node badge pills, double-click triggers, and prominent action buttons verified live in browser with 0 errors.
- **Files Touched (6):** `M src/components/Views/AmendmentsView.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/ConceptWebGraphView.tsx`, `M src/components/Views/DoctrinesHubView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/PrecedentLineageView.tsx`
- **Git HEAD:** `main` @ `98ed436`

### [2026-11-21 11:48:03 (+05:30)] Sync project log with commit 35dec72 (DONE)
- **Details:** Final log sync
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `35dec72`

### [2026-11-21 11:47:08 (+05:30)] Remove all gradients and glowing fog from Knowledge Graphs and Precedent Lineage (DONE)
- **Details:** Removed SVG radial gradient nebulas, blurry neon glow filters, timeline rainbow gradient, and purple banner gradients from ConceptWebGraphView and PrecedentLineageView, giving a crisp Obsidian/Neo4j-style vector dark canvas
- **Files Touched (2):** `M src/components/Views/ConceptWebGraphView.tsx`, `M src/components/Views/PrecedentLineageView.tsx`
- **Git HEAD:** `main` @ `a7f7831`

### [2026-11-21 01:54:57 (+05:30)] Sync project log with commit 0d4bd48 (DONE)
- **Details:** Final log sync
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `0d4bd48`

### [2026-11-21 01:54:22 (+05:30)] Refactor color hierarchy: remove rainbow clutter and restrict colors strictly to key words (DONE)
- **Details:** Toned down all 12 quick trigger buttons, Daily Workout cards and tabs, learning gateway pillars, and concept web controls to neutral surfaces; restricted vivid color highlights strictly to key statutory article numbers (+89/+90 rule, Art 72, Art 161) and critical verdicts
- **Files Touched (3):** `M src/components/Common/DailyConstitutionalWorkout.tsx`, `M src/components/Views/ConceptWebGraphView.tsx`, `M src/components/Views/OverviewDashboard.tsx`
- **Git HEAD:** `main` @ `718f0ba`

### [2026-11-20 23:19:00 (+05:30)] Sync PROJECT_LOG for commit 7ff35ca (DONE)
- **Details:** All upgraded Knowledge Graph features committed cleanly
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `7ff35ca`

### [2026-11-20 23:18:10 (+05:30)] Upgrade Knowledge Graph with Force Drag Physics, Constitutional Path-Finder, Edge Relations, and Fullscreen Cockpit (DONE)
- **Details:** Expanded conceptWebData.ts to 42 curated nodes and semantic edges with BFS path-finder. Upgraded ConceptWebGraphView.tsx with drag-and-drop node physics, canvas pan and zoom, Mode A (Constellation Explorer) vs Mode B (Path-Finder with judicial bridges), edge relationship tags, fullscreen cockpit with floating glass dossier, and verified clean build.
- **Files Touched (2):** `M src/components/Views/ConceptWebGraphView.tsx`, `M src/data/conceptWebData.ts`
- **Git HEAD:** `main` @ `c7096ab`

### [2026-11-20 21:18:09 (+05:30)] Sync PROJECT_LOG for commit 76d187c (DONE)
- **Details:** All 3 features committed with 0 errors
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `76d187c`

### [2026-11-20 21:17:16 (+05:30)] Add Daily Constitutional Workout, Precedent Duel Battle-Cards Arena, and Interactive Concept Web Knowledge Graph (DONE)
- **Details:** Created DailyConstitutionalWorkout.tsx (4-card habit loop with streak & XP), PrecedentDuelArena.tsx (head-to-head battle card showdown with Battle IQ challenges), ConceptWebGraphView.tsx (2D interactive constellation node web with cluster filters, node inspector, and click traversal), dailyWorkoutData.ts, conceptWebData.ts; integrated into OverviewDashboard, PrecedentClashView, and PrecedentLineageView. Build verified cleanly.
- **Files Touched (8):** `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/PrecedentClashView.tsx`, `M src/components/Views/PrecedentLineageView.tsx`, `?? src/components/Common/DailyConstitutionalWorkout.tsx`, `?? src/components/Views/ConceptWebGraphView.tsx`, `?? src/components/Views/PrecedentDuelArena.tsx`, `?? src/data/conceptWebData.ts`, `?? src/data/dailyWorkoutData.ts`
- **Git HEAD:** `main` @ `bda5d1d`

### [2026-11-20 16:01:54 (+05:30)] Sync project log with commit d003041 (DONE)
- **Details:** All 3 speed-mastery features committed and verified cleanly
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `d003041`

### [2026-11-20 16:01:14 (+05:30)] Add Pocket Cheatsheet Modal, Trap-Buster Arcade game, and Command Palette speed-hack indexing (DONE)
- **Details:** Created PocketCheatsheetModal.tsx (print-ready 2-page cheatsheet with +89/+90 pairs, majority rules, mnemonics, cheat codes), TrapBusterGame.tsx (30s True/False reflex game with sound, streaks, XP), trapBusterData.ts (20 high-yield assertion traps), precedentLineagesData.ts, integrated deep search in SearchModal.tsx, and verified clean build.
- **Files Touched (8):** `M src/components/Common/SearchModal.tsx`, `M src/components/Views/ArcadeHubView.tsx`, `M src/components/Views/FastTrackMasteryView.tsx`, `M src/components/Views/PrecedentLineageView.tsx`, `?? src/components/Common/PocketCheatsheetModal.tsx`, `?? src/components/Views/Arcade/TrapBusterGame.tsx`, `?? src/data/precedentLineagesData.ts`, `?? src/data/trapBusterData.ts`
- **Git HEAD:** `main` @ `094e7fd`

### [2026-11-20 15:23:22 (+05:30)] Added Bidirectional Article Solver, Constitutional Majority Matrix with Live Simulator, and Knowledge Graph Navigation (DONE)
- **Details:** Implemented real-time bidirectional +89/-90 solver, Constitutional Majority Matrix decoding all 4 majority types with live parliamentary chamber sliders, renamed sidebar tab to Knowledge Graphs (Trees), and added direct navigation from Overview and Speed Hacks.
- **Files Touched (4):** `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/FastTrackMasteryView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/data/fastTrackHacksData.ts`
- **Git HEAD:** `main` @ `593b6ff`

### [2026-11-20 14:12:01 (+05:30)] Converted +89/+90 speed hack tiles into responsive inline expandable accordions (DONE)
- **Details:** Transformed disconnected two-column grid into self-contained accordion cards with animated chevron rotation, inline mathematical bridge, conceptual bridge, critical divergence, examiner trap, benchmark precedent, Bare Act direct navigation, and Expand/Collapse All controls. Tested and verified in live browser.
- **Files Touched (2):** `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/FastTrackMasteryView.tsx`
- **Git HEAD:** `main` @ `e952afe`

### [2026-11-20 13:35:31 (+05:30)] Added Contextual Speed Hacks in Bare Act Explorer and 7 Master Cheat Codes Wall (DONE)
- **Details:** Embedded dynamic speed hack banners in ArticlesMasterView linking paired articles with 1-click jumps, and added the 7 Master Cheat Codes Wall tab in FastTrackMasteryView with P-E-J-S-L-A, 15 percent ministry cap, and 62 vs 65 retirement staircase
- **Files Touched (3):** `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/FastTrackMasteryView.tsx`, `M src/data/fastTrackHacksData.ts`
- **Git HEAD:** `main` @ `b3963a3`

### [2026-11-20 13:08:21 (+05:30)] Built Fast-Track Constitutional Mastery Vault with Magic +89/+90 Rule & Mnemonic Engines (DONE)
- **Details:** Added fastTrackHacksData and FastTrackMasteryView featuring 23 +89/+90 conversion pairs with interactive calculator, 8 mnemonic engines (TEARS OF OLD PM, EDOUT, SAUMRT, EDS, HMPCQ, 21+71=92, SSSDR, 371 States), +4 Emergency Triad, 60s rapid reflex sprint, and printable pocket formula sheet
- **Files Touched (5):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `?? src/components/Views/FastTrackMasteryView.tsx`, `?? src/data/fastTrackHacksData.ts`
- **Git HEAD:** `main` @ `9c25d8b`

### [2026-11-20 12:41:21 (+05:30)] Built Constitutional Readiness Index (CRI) and 25-Part Syllabus Heatmap (DONE)
- **Details:** Added readinessIndexService and ReadinessIndexView featuring exam weighting profiles, radial SVG gauge, 3-part critical blindspots sentinel, chromatic 25-part heatmap grid and category views, deep-dive diagnostic drawer, 10-Q live diagnostic test challenge, self-calibration slider, and printable audit report
- **Files Touched (5):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `?? src/components/Views/ReadinessIndexView.tsx`, `?? src/services/readinessIndexService.ts`
- **Git HEAD:** `main` @ `12c64b5`

### [2026-11-19 14:06:34 (+05:30)] Expand Mains Mock Simulator with 12 multi-tier drills and custom paper builder (DONE)
- **Details:** Added 4 full 3-hr papers (DJS, UP PCS-J, BJS, UPSC Law), 4 1-hr sectional sprints, 4 30-min rapid drills, and an interactive custom exam generator pulling from the 100-question master vault. Verified live in browser at localhost:5173 with 0 errors.
- **Files Touched (1):** `M src/components/Views/MainsMockExamSimulatorView.tsx`
- **Git HEAD:** `main` @ `5bbabe8`

### [2026-11-19 14:00:19 (+05:30)] Implement Instant Answer Evaluator, Precedent Clash Arena, Judgment Writing Lab, and 3-Hour Mains Mock Hall (DONE)
- **Details:** Delivered answerEvaluatorService.ts, AnswerEvaluationCard.tsx, precedentClashesData.ts (10 battles), PrecedentClashView.tsx, judgmentLabData.ts, JudgmentWritingLabView.tsx, and MainsMockExamSimulatorView.tsx. Verified live in browser at localhost:5173 with 0 errors.
- **Files Touched (12):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/PyqVaultView.tsx`, `M src/types/mainsQuestionTypes.ts`, `?? src/components/Common/AnswerEvaluationCard.tsx`, `?? src/components/Views/JudgmentWritingLabView.tsx`, `?? src/components/Views/MainsMockExamSimulatorView.tsx`, `?? src/components/Views/PrecedentClashView.tsx`, `?? src/data/judgmentLabData.ts`, `?? src/data/precedentClashesData.ts`, `?? src/services/answerEvaluatorService.ts`
- **Git HEAD:** `main` @ `96d143e`

### [2026-11-19 13:02:43 (+05:30)] Complete 100-Question Mains Master Question Bank with Batch 3 and Batch 4 integration (DONE)
- **Details:** Delivered 30 questions in mainsBatch3.ts and 26 questions in mainsBatch4.ts to achieve full 100-question vault across 5M, 10M, 15M, and 20M+ marks tiers. Verified in browser at localhost:5173 with 0 errors, hover intel callouts, and clean build.
- **Files Touched (3):** `M src/data/mainsQuestionsData.ts`, `?? src/data/mains/mainsBatch3.ts`, `?? src/data/mains/mainsBatch4.ts`
- **Git HEAD:** `main` @ `46802c4`

### [2026-11-19 12:24:49 (+05:30)] Expand Mains Master Question Bank to 44 Questions (Batch 2) (DONE)
- **Details:** Added src/data/mains/mainsBatch1.ts (19 questions) and src/data/mains/mainsBatch2.ts (25 new questions) covering Pith & Substance, Colourable Legislation, Habeas Corpus, Mandamus, Fundamental Duties, Territorial Nexus, EWS 103rd Amendment, Reservations in Promotion (Nagaraj/Jarnail Singh), Commercial Speech, Custodial Violence Compensation, Handcuffing/Solitary Confinement, Pardoning Power, Re-promulgation of Ordinances, Speedy Trial, Passive Euthanasia (Common Cause 2023), Minority Institutions (CMC Vellore), Anti-Defection (Subhash Desai 2023), Quashing FIRs (Bhajan Lal/Neeharika), Repugnancy under Art 254, Election Commission Autonomy (Anoop Baranwal 2023), PIL Locus Standi (Chaufal), President's Rule (Bommai), Harmonious Construction (Minerva Mills), Civil Servants Art 311 (Tulsiram Patel), and Art 370 Abrogation (2023 Bench). Total in app: 68 Mains questions.
- **Files Touched (2):** `M src/data/mainsQuestionsData.ts`, `?? src/data/mains/`
- **Git HEAD:** `main` @ `a025b61`

### [2026-11-19 11:55:59 (+05:30)] Add Mains Exam Question Bank, Interactive Hover Callouts, Marks Filters, Live Word Pacer & Handwritten Page Meter (DONE)
- **Details:** Created src/types/mainsQuestionTypes.ts, QuestionIntelHoverCard.tsx, mainsQuestionsData.ts with authentic PYQs across 5M/10M/15M/20M/25M marks tiers, and upgraded PyqVaultView.tsx with marks/exam filters, live word-to-page gauge, and marks-calibrated timer. Verified via browser subagent with 0 console errors.
- **Files Touched (5):** `M src/components/Views/PyqVaultView.tsx`, `M src/data/allIndiaJudicialTopics.ts`, `?? src/components/Common/QuestionIntelHoverCard.tsx`, `?? src/data/mainsQuestionsData.ts`, `?? src/types/mainsQuestionTypes.ts`
- **Git HEAD:** `main` @ `78c5f7d`

### [2026-11-19 11:18:26 (+05:30)] Harmonize Real Case Stories and Bare Act Explorer with Theme Tokens (DONE)
- **Details:** Finalized commit badc8f6 eliminating harsh amber/yellow in favor of native CSS theme variables.
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `badc8f6`

### [2026-11-19 11:17:59 (+05:30)] Harmonize Real Case Stories and Bare Act Explorer with Theme Tokens (DONE)
- **Details:** Replaced all hardcoded amber/yellow Tailwind classes with dynamic CSS theme tokens (var(--accent), var(--accent-contrast), var(--badge-bg), var(--badge-border)). Fixed color clashing in Mono Pink and all other themes.
- **Files Touched (2):** `M src/components/Views/ArticleRealCaseStoryTab.tsx`, `M src/components/Views/ArticlesMasterView.tsx`
- **Git HEAD:** `main` @ `75be064`

### [2026-11-19 11:05:11 (+05:30)] Expand Real Case Law Stories to 65 Landmark Precedents across Parts I to XXI (DONE)
- **Details:** Finalized commit 852dd5a with 65 authentic Indian Law Reports case stories and multi-case article selector.
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `852dd5a`

### [2026-11-19 11:04:43 (+05:30)] Expand Real Case Law Stories to 65 Landmark Precedents across Parts I to XXI (DONE)
- **Details:** Added 37 new authentic courtroom dramas from official Indian Law Reports (AIR/SCC/SCR) including Romesh Thappar, Shirur Mutt, TMA Pai, Minerva Mills, Property Owners Association, Shamsher Singh, Sita Soren, Golaknath, and Kihoto Hollohan. Added multi-case precedent selector for articles with multiple landmark decisions.
- **Files Touched (3):** `M src/components/Views/ArticleRealCaseStoryTab.tsx`, `M src/data/realCaseStoriesData.ts`, `M src/services/caseStoryService.ts`
- **Git HEAD:** `main` @ `a15f579`

### [2026-11-19 01:36:06 (+05:30)] Add 100% Authentic Real Case Law Stories across Bare Act Articles (DONE)
- **Details:** Finalized commit e3a6613 with full real case stories dataset, 4-chapter narrative UI, directory badges, and seamless Bare Act integration.
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `e3a6613`

### [2026-11-19 01:35:23 (+05:30)] Add 100% Authentic Real Case Law Stories across Bare Act Articles (DONE)
- **Details:** Implemented comprehensive authentic Indian Law Reports (AIR/SCC/SCR) case stories across Parts I-XXI with 4-chapter narrative structure, courtroom debate, landmark verbatim holdings, living legacy, directory badges, and seamless reader integration. Zero build errors.
- **Files Touched (4):** `M src/components/Views/ArticlesMasterView.tsx`, `?? src/components/Views/ArticleRealCaseStoryTab.tsx`, `?? src/data/realCaseStoriesData.ts`, `?? src/services/caseStoryService.ts`
- **Git HEAD:** `main` @ `7aac50b`

### [2026-11-19 01:28:37 (+05:30)] Add 100% Authentic Real Case Law Stories for Constitutional Articles (DONE)
- **Details:** Created RealCaseStoriesData with 100% documented law report records (AIR/SCC/SCR), CaseStoryService, ArticleRealCaseStoryTab with 4-chapter narrative dossiers (Ground Facts, Courtroom Clash, Verbatim Ratio, Living Legacy), integrated Real Case Story tab and STORY badges into Bare Act Explorer
- **Files Touched (4):** `M src/components/Views/ArticlesMasterView.tsx`, `?? src/components/Views/ArticleRealCaseStoryTab.tsx`, `?? src/data/realCaseStoriesData.ts`, `?? src/services/caseStoryService.ts`
- **Git HEAD:** `main` @ `7aac50b`

### [2026-11-19 00:25:55 (+05:30)] Committed Constitutional Arcade (8554304) (DONE)
- **Details:** Ready for GitHub push sync
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `8554304`

### [2026-11-19 00:25:12 (+05:30)] Add Constitutional Arcade with Chief Justice Bench Simulator, 60s Article Blitz, Writs Emergency Room, and Judicial Career Progression (DONE)
- **Details:** E2E browser tested live: Chief Justice 5-Judge Bench Simulator with 4 crisis dockets, 60s Article Blitz with combo multipliers & keyboard 1-4 shortcuts, Writs Emergency Room with 8 citizen scenarios, 7-tier Judicial Career Rank system (Intern to CJI) with 12 badges, Web Audio arcade sound engine, and zero console errors
- **Files Touched (11):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/services/progressVaultService.ts`, `?? src/components/Views/Arcade/`, `?? src/components/Views/ArcadeHubView.tsx`, `?? src/data/articleBlitzData.ts`, `?? src/data/benchSimulatorData.ts`, `?? src/data/writsEmergencyData.ts`, `?? src/services/arcadeAudioService.ts`, `?? src/services/judicialCareerService.ts`
- **Git HEAD:** `main` @ `3ce9f3d`

### [2026-11-19 00:21:10 (+05:30)] Build Constitutional Arcade Gaming Hub with CJ Bench Simulator, 60s Article Blitz, Writs Emergency Room, and Judicial Career Progression (DONE)
- **Details:** Created JudicialCareerService with 7 ranks (Intern to CJI), 12 badges, Web Audio arcade audio engine; built Chief Justice Bench Simulator with 4 detailed constitutional crisis petitions; built 60s Article Blitz speed recall; built Writs Emergency Room with 8 citizen scenarios; integrated with Overview and Sidebar
- **Files Touched (11):** `M src/App.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/services/progressVaultService.ts`, `?? src/components/Views/Arcade/`, `?? src/components/Views/ArcadeHubView.tsx`, `?? src/data/articleBlitzData.ts`, `?? src/data/benchSimulatorData.ts`, `?? src/data/writsEmergencyData.ts`, `?? src/services/arcadeAudioService.ts`, `?? src/services/judicialCareerService.ts`
- **Git HEAD:** `main` @ `3ce9f3d`

### [2026-11-18 23:29:47 (+05:30)] Committed 106 Amendments, ELI5 modes, Progress Vault, and code splitting (DONE)
- **Details:** Committed as 1603e66. Ready for GitHub push sync
- **Files Touched:** No working-tree file diffs
- **Git HEAD:** `main` @ `1603e66`

### [2026-11-18 23:29:08 (+05:30)] Verified 106 Amendments, ELI5 modes, Progress Vault, and code splitting in live browser (DONE)
- **Details:** E2E browser verification confirmed all 106 Amendments with ELI5, Progress Vault export/restore modal, Schedules & Landmark Cases ELI5 toggles, and zero console errors
- **Files Touched (14):** `M src/App.tsx`, `M src/components/Common/GlobalDictionaryModal.tsx`, `M src/components/Layout/Header.tsx`, `M src/components/Views/AmendmentsView.tsx`, `M src/components/Views/FlashcardsView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/SchedulesView.tsx`, `M src/context/ThemeContext.tsx`, `M src/data/amendmentsData.ts`, `M src/services/flashcardService.ts`, `?? src/components/Common/ProgressVaultModal.tsx`, `?? src/services/flashcardPinStore.ts`, `?? src/services/progressVaultService.ts`
- **Git HEAD:** `main` @ `9e33658`

### [2026-11-18 23:24:28 (+05:30)] Complete 106 Amendments, ELI5 modes for Cases/Schedules, Progress Vault backup, and code-split lazy loading (DONE)
- **Details:** Populated all 106 Amendments (1951-2023) with ELI5/exam hooks; added ELI5 toggles to Landmark Cases and Schedules; created Progress Vault JSON export/restore; added live Study Readiness strip to Overview; code-split secondary views with React.lazy; verified build in 19.68s
- **Files Touched (14):** `M src/App.tsx`, `M src/components/Common/GlobalDictionaryModal.tsx`, `M src/components/Layout/Header.tsx`, `M src/components/Views/AmendmentsView.tsx`, `M src/components/Views/FlashcardsView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/OverviewDashboard.tsx`, `M src/components/Views/SchedulesView.tsx`, `M src/context/ThemeContext.tsx`, `M src/data/amendmentsData.ts`, `M src/services/flashcardService.ts`, `?? src/components/Common/ProgressVaultModal.tsx`, `?? src/services/flashcardPinStore.ts`, `?? src/services/progressVaultService.ts`
- **Git HEAD:** `main` @ `9e33658`

### [2026-11-18 22:59:54 (+05:30)] Expanded 5-Box Leitner SRS Flashcards app-wide across all datasets, views, and all 15 Bootcamp Days (DONE)
- **Details:** Upgraded flashcardService.ts with dynamic zero-duplicate hydration for all 505 Bare Act Articles, 136 Landmark Cases, 12 Schedules, 10 Doctrines, 20 Amendments, 215 Legal Dictionary terms/maxims, 15 Bootcamp Days, Mistakes Bank, custom cards, and lightweight v3 localStorage progress store with v1/v2 migration. Added launchFlashcardDeck/togglePinFlashcard to ThemeContext. Upgraded FlashcardsView with search, Part/Topic/Day/Category sub-filters, ELI5 card backs, Pin/Focus queue, shuffle, and custom card creator. Created BootcampDayFlashcards and embedded as Sub-Tab 7 & Task 7 in StudyBootcampView. Wired SRS Drill & Pin buttons across ArticlesMasterView, TopicDetailView, LandmarkCasesView, DoctrinesHubView, SchedulesView, AmendmentsView, DictionaryView, GlobalDictionaryModal, MistakesNotebookView, and Sidebar. Verified via tsc -b && vite build (0 errors) and live browser check on http://localhost:5173/.
- **Files Touched (15):** `M src/components/Common/GlobalDictionaryModal.tsx`, `M src/components/Layout/Sidebar.tsx`, `M src/components/Views/AmendmentsView.tsx`, `M src/components/Views/ArticlesMasterView.tsx`, `M src/components/Views/DictionaryView.tsx`, `M src/components/Views/DoctrinesHubView.tsx`, `M src/components/Views/FlashcardsView.tsx`, `M src/components/Views/LandmarkCasesView.tsx`, `M src/components/Views/MistakesNotebookView.tsx`, `M src/components/Views/SchedulesView.tsx`, `M src/components/Views/StudyBootcampView.tsx`, `M src/components/Views/TopicDetailView.tsx`, `M src/context/ThemeContext.tsx`, `M src/services/flashcardService.ts`, `?? src/components/Views/BootcampDayFlashcards.tsx`
- **Git HEAD:** `main` @ `7da595c`

### [2026-11-18 20:57:47 (+05:30)] Established automated persistent project log and always-on workspace logging rule (DONE)
- **Details:** Created scripts/updateProjectLog.cjs (npm run log:update), AGENTS.md always-on workspace rule, and generated full PROJECT_LOG.md indexing all project files, steps, and 60 git commits.
- **Files Touched (3):** `M package.json`, `?? AGENTS.md`, `?? scripts/updateProjectLog.cjs`
- **Git HEAD:** `main` @ `c4ae501`

### [2026-11-18 20:57:45 (+05:30)] Recovered full repository from GitHub (origin/main @ c4ae501) after external drive corruption (DONE)
- **Details:** Cloned 60 commits and 232 tracked files into i:\projects\constitution, restored node_modules via npm install, verified tsc -b && vite build (0 errors, 6.84s), and verified live preview on http://localhost:5173/ (Landing, Preamble, 4-stage roadmap, Bare Act Explorer + ELI5 toggle, 0 console errors).
- **Files Touched (7):** `package.json`, `package-lock.json`, `index.html`, `vite.config.ts`, `src/**`, `public/**`, `scripts/**`
- **Git HEAD:** `main` @ `c4ae501`

<!-- AUTO:STEPS:END -->

---

## Complete File Inventory

<!-- AUTO:FILES:START -->
> Indexed **399** project files across **37** directories (excluding `node_modules/`, `dist/`, `.git/`).

### `(root)` (13 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `.gitignore` | 287 B | 26 | `3fcf3c8` (2026-11-14) |
| `.oxlintrc.json` | 253 B | 9 | `3c486dd` (2026-11-13) |
| `AGENTS.md` | 1.4 KB | 19 | `7da595c` (2026-11-18) |
| `index.html` | 1.7 KB | 23 | `102e41a` (2026-11-29) |
| `package-lock.json` | 79.6 KB | 2432 | `14299dd` (2026-11-28) |
| `package.json` | 904 B | 36 | `14299dd` (2026-11-28) |
| `PROJECT_LOG.md` | 135.6 KB | 1303 | `9f98ad9` (2026-11-29) |
| `README.md` | 10.3 KB | 128 | `fda46bc` (2026-11-28) |
| `tsconfig.app.json` | 683 B | 27 | `3c486dd` (2026-11-13) |
| `tsconfig.json` | 126 B | 8 | `3c486dd` (2026-11-13) |
| `tsconfig.node.json` | 581 B | 24 | `3c486dd` (2026-11-13) |
| `vite.config.ts` | 1.9 KB | 72 | `b1c3ef9` (2026-11-28) |
| `wrangler.jsonc` | 162 B | — | new (uncommitted) |

### `public` (4 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `public/favicon.svg` | 9.3 KB | 1 | `3c486dd` (2026-11-13) |
| `public/icons.svg` | 4.9 KB | 25 | `3c486dd` (2026-11-13) |
| `public/manifest.json` | 760 B | 28 | `f697564` (2026-11-26) |
| `public/sw.js` | 2.1 KB | 73 | `f697564` (2026-11-26) |

### `public/data/case-studies` (15 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `public/data/case-studies/day1.json` | 971.9 KB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day10.json` | 1.06 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day11.json` | 1.01 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day12.json` | 1.11 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day13.json` | 1.07 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day14.json` | 1.09 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day15.json` | 1.08 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day2.json` | 1.05 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day3.json` | 1.04 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day4.json` | 1.06 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day5.json` | 1.01 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day6.json` | 1.06 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day7.json` | 1.09 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day8.json` | 1.13 MB | 1 | `957f8a4` (2026-11-26) |
| `public/data/case-studies/day9.json` | 1.17 MB | 1 | `957f8a4` (2026-11-26) |

### `public/data/part-case-studies` (26 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `public/data/part-case-studies/part-1.json` | 777.0 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-10.json` | 805.2 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-11.json` | 770.5 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-12.json` | 796.7 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-13.json` | 854.1 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-14.json` | 797.0 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-14a.json` | 843.4 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-15.json` | 808.9 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-16.json` | 832.4 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-17.json` | 805.3 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-18.json` | 800.9 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-19.json` | 831.4 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-2.json` | 763.0 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-20.json` | 818.1 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-21.json` | 850.5 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-22.json` | 827.1 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-3.json` | 734.2 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-4.json` | 762.1 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-4a.json` | 787.1 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-5.json` | 762.4 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-6.json` | 742.2 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-7.json` | 713.8 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-8.json` | 816.6 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-9.json` | 764.1 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-9a.json` | 803.7 KB | 1 | `2d653a6` (2026-11-26) |
| `public/data/part-case-studies/part-9b.json` | 811.1 KB | 1 | `2d653a6` (2026-11-26) |

### `scripts` (5 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `scripts/buildBareActDataset.cjs` | 149.0 KB | 598 | `3db5394` (2026-11-16) |
| `scripts/generate_case_studies.py` | 14.7 KB | — | `957f8a4` (2026-11-26) |
| `scripts/generate_part_case_studies.py` | 12.3 KB | — | `2d653a6` (2026-11-26) |
| `scripts/smoke_check.py` | 4.7 KB | — | `fa4d58c` (2026-11-28) |
| `scripts/updateProjectLog.cjs` | 10.2 KB | 345 | `7da595c` (2026-11-18) |

### `src` (3 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/App.tsx` | 12.8 KB | 268 | `8db2378` (2026-11-28) |
| `src/index.css` | 24.8 KB | 905 | `102e41a` (2026-11-29) |
| `src/main.tsx` | 570 B | 20 | `ea3d899` (2026-11-16) |

### `src/assets` (3 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/assets/hero.png` | 12.8 KB | — | `3c486dd` (2026-11-13) |
| `src/assets/react.svg` | 4.0 KB | 1 | `3c486dd` (2026-11-13) |
| `src/assets/vite.svg` | 8.5 KB | 2 | `3c486dd` (2026-11-13) |

### `src/components/Common` (14 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/components/Common/AnnotatedLegalText.tsx` | 9.2 KB | 246 | `409818a` (2026-11-14) |
| `src/components/Common/AnswerEvaluationCard.tsx` | 12.9 KB | 298 | `5bbabe8` (2026-11-19) |
| `src/components/Common/ChapterComprehensionLab.tsx` | 24.7 KB | 596 | `7bbd76a` (2026-11-27) |
| `src/components/Common/ConstitutionalWatermark.tsx` | 7.2 KB | 152 | `f697564` (2026-11-26) |
| `src/components/Common/DailyConstitutionalWorkout.tsx` | 25.7 KB | 535 | `9f98ad9` (2026-11-29) |
| `src/components/Common/DotMatrixPulse.tsx` | 8.4 KB | 259 | `c7444b5` (2026-11-28) |
| `src/components/Common/EditorialMotionCards.tsx` | 17.1 KB | 463 | `6bc64ad` (2026-11-29) |
| `src/components/Common/GlobalDictionaryModal.tsx` | 21.8 KB | 474 | `8a3a645` (2026-11-26) |
| `src/components/Common/MicroInteractions.tsx` | 14.3 KB | 404 | `4922dd0` (2026-11-28) |
| `src/components/Common/PocketCheatsheetModal.tsx` | 10.8 KB | 224 | `d003041` (2026-11-20) |
| `src/components/Common/ProgressVaultModal.tsx` | 10.9 KB | 272 | `4922dd0` (2026-11-28) |
| `src/components/Common/QuestionIntelHoverCard.tsx` | 10.5 KB | 255 | `a025b61` (2026-11-19) |
| `src/components/Common/SearchModal.tsx` | 19.6 KB | 495 | `5c4ca12` (2026-11-27) |
| `src/components/Common/UniversalDictionaryPopover.tsx` | 10.8 KB | 292 | `b351247` (2026-11-15) |

### `src/components/Layout` (4 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/components/Layout/Header.tsx` | 7.9 KB | 145 | `8db2378` (2026-11-28) |
| `src/components/Layout/HeaderFocusPopover.tsx` | 9.7 KB | 240 | `8db2378` (2026-11-28) |
| `src/components/Layout/Sidebar.tsx` | 17.2 KB | 352 | `8a3a645` (2026-11-26) |
| `src/components/Layout/ThemeSelector.tsx` | 13.7 KB | 327 | `6bc64ad` (2026-11-29) |

### `src/components/VectorDiagrams` (28 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/components/VectorDiagrams/AmendmentPipelineSVG.tsx` | 13.4 KB | 261 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/Article21EvolutionSVG.tsx` | 8.6 KB | 192 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/AsymmetricFederalismSVG.tsx` | 9.1 KB | 199 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/BasicStructureEvolutionSVG.tsx` | 10.2 KB | 241 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/CivilServicesSafeguardsSVG.tsx` | 12.7 KB | 183 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/ConstitutionalBlueprintEngineSVG.tsx` | 39.5 KB | 926 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/CriminalConstitutionalPipelineSVG.tsx` | 19.7 KB | 402 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/DPSPvsFRHarmonySVG.tsx` | 10.8 KB | 214 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/ElectoralArchitectureSVG.tsx` | 7.3 KB | 109 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/EmergencyMatrixSVG.tsx` | 10.3 KB | 198 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/ExecutiveClemencyArchitectureSVG.tsx` | 27.8 KB | 559 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/FederalRelationsSVG.tsx` | 10.4 KB | 237 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/FundamentalRightsFunnelSVG.tsx` | 20.9 KB | 356 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/GovernorAssentOrdinanceSVG.tsx` | 13.0 KB | 206 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/GSTCouncilFiscalSVG.tsx` | 12.6 KB | 188 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/LegislativePassageSVG.tsx` | 11.4 KB | 219 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/LocalSelfGovernmentSVG.tsx` | 14.9 KB | 275 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/MajoritiesThresholdSVG.tsx` | 11.3 KB | 248 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/ParliamentaryHouseProceduresSVG.tsx` | 17.4 KB | 269 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/PreambleArchitectureSVG.tsx` | 11.0 KB | 256 | `6bc64ad` (2026-11-29) |
| `src/components/VectorDiagrams/PrecedentLineageSVG.tsx` | 58.0 KB | 1127 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/PresidentElectoralImpeachmentSVG.tsx` | 18.0 KB | 330 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/ReservationEvolutionSVG.tsx` | 13.5 KB | 233 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/SchedulesGenealogySVG.tsx` | 6.0 KB | 143 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/SeparationOfPowersSVG.tsx` | 15.0 KB | 279 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/SupremeCourtJurisdictionSVG.tsx` | 12.7 KB | 220 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/TerritoryCitizenshipFlowSVG.tsx` | 18.5 KB | 299 | `c87eb51` (2026-11-27) |
| `src/components/VectorDiagrams/WritsMatrixSVG.tsx` | 17.2 KB | 424 | `c87eb51` (2026-11-27) |

### `src/components/Views` (41 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/components/Views/AmendmentsView.tsx` | 34.9 KB | 713 | `8a3a645` (2026-11-26) |
| `src/components/Views/ArcadeHubView.tsx` | 11.1 KB | 270 | `f697564` (2026-11-26) |
| `src/components/Views/ArticleExamIntelTab.tsx` | 26.1 KB | 584 | `3d89178` (2026-11-22) |
| `src/components/Views/ArticleRealCaseStoryTab.tsx` | 11.4 KB | 253 | `78c5f7d` (2026-11-19) |
| `src/components/Views/ArticlesMasterView.tsx` | 81.8 KB | 1608 | `4922dd0` (2026-11-28) |
| `src/components/Views/AudioBriefingsView.tsx` | 17.7 KB | 393 | `ea3d899` (2026-11-16) |
| `src/components/Views/BootcampDayFlashcards.tsx` | 17.3 KB | 377 | `9e33658` (2026-11-18) |
| `src/components/Views/BootcampDayMemoryGame.tsx` | 24.7 KB | 613 | `ef6f11d` (2026-11-17) |
| `src/components/Views/ComparativeLawView.tsx` | 7.8 KB | 162 | `409818a` (2026-11-14) |
| `src/components/Views/ConceptWebGraphView.tsx` | 60.9 KB | 1467 | `8a3a645` (2026-11-26) |
| `src/components/Views/ConstitutionalBodiesView.tsx` | 32.9 KB | 689 | `dbf046c` (2026-11-27) |
| `src/components/Views/DeadlinesMatrixView.tsx` | 16.6 KB | 355 | `5c4ca12` (2026-11-27) |
| `src/components/Views/DictionaryView.tsx` | 13.3 KB | 270 | `9e33658` (2026-11-18) |
| `src/components/Views/DoctrinesHubView.tsx` | 24.1 KB | 476 | `5a91b93` (2026-11-26) |
| `src/components/Views/FastTrackMasteryView.tsx` | 96.1 KB | 1837 | `d32e8e2` (2026-11-21) |
| `src/components/Views/FederalRelationsView.tsx` | 29.9 KB | 601 | `8a3a645` (2026-11-26) |
| `src/components/Views/FlashcardsView.tsx` | 53.3 KB | 1171 | `78d0908` (2026-11-27) |
| `src/components/Views/FocusTimerView.tsx` | 8.9 KB | 207 | `c7444b5` (2026-11-28) |
| `src/components/Views/JudgmentWritingLabView.tsx` | 23.5 KB | 470 | `dbf046c` (2026-11-27) |
| `src/components/Views/LandmarkCasesView.tsx` | 55.5 KB | 1028 | `5c4ca12` (2026-11-27) |
| `src/components/Views/MainsAnswerWritingLabView.tsx` | 83.9 KB | 1711 | `d504081` (2026-11-22) |
| `src/components/Views/MainsMockExamSimulatorView.tsx` | 42.2 KB | 938 | `12c64b5` (2026-11-19) |
| `src/components/Views/MajoritiesLabView.tsx` | 33.7 KB | 674 | `5c4ca12` (2026-11-27) |
| `src/components/Views/MistakesNotebookView.tsx` | 23.2 KB | 522 | `4922dd0` (2026-11-28) |
| `src/components/Views/MockExamSimulatorView.tsx` | 35.0 KB | 815 | `a058cc1` (2026-11-16) |
| `src/components/Views/NegativeMarkingSimulatorView.tsx` | 29.5 KB | 632 | `5c4ca12` (2026-11-27) |
| `src/components/Views/OverviewDashboard.tsx` | 25.5 KB | 478 | `5c4ca12` (2026-11-27) |
| `src/components/Views/PrecedentClashView.tsx` | 23.7 KB | 475 | `f0a81f6` (2026-11-21) |
| `src/components/Views/PrecedentDuelArena.tsx` | 13.8 KB | 314 | `5294c7c` (2026-11-21) |
| `src/components/Views/PrecedentLineageView.tsx` | 26.9 KB | 589 | `f697564` (2026-11-26) |
| `src/components/Views/PrintableRevisionView.tsx` | 11.7 KB | 235 | `f697564` (2026-11-26) |
| `src/components/Views/PyqVaultView.tsx` | 120.5 KB | 2244 | `59d7a9d` (2026-11-22) |
| `src/components/Views/QuizMasteryView.tsx` | 10.9 KB | 248 | `dbf046c` (2026-11-27) |
| `src/components/Views/ReadinessIndexView.tsx` | 98.4 KB | 1888 | `5c4ca12` (2026-11-27) |
| `src/components/Views/SchedulesView.tsx` | 13.8 KB | 240 | `dbf046c` (2026-11-27) |
| `src/components/Views/SocraticTutorView.tsx` | 28.0 KB | 595 | `326e167` (2026-11-22) |
| `src/components/Views/StudyBootcampView.tsx` | 126.7 KB | 2483 | `5c4ca12` (2026-11-27) |
| `src/components/Views/TileMatcherGameView.tsx` | 25.3 KB | 602 | `ef6f11d` (2026-11-17) |
| `src/components/Views/TopicDetailView.tsx` | 52.7 KB | 1033 | `d6b9ff6` (2026-11-27) |
| `src/components/Views/VisualLabView.tsx` | 32.0 KB | 731 | `f697564` (2026-11-26) |
| `src/components/Views/WritsEmergencyMatrixView.tsx` | 28.2 KB | 540 | `dbf046c` (2026-11-27) |

### `src/components/Views/Arcade` (14 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/components/Views/Arcade/ArticleBlitzGame.tsx` | 21.4 KB | 504 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/CareerBadgesModal.tsx` | 6.8 KB | 160 | `8a3a645` (2026-11-26) |
| `src/components/Views/Arcade/ChiefJusticeBenchSimulator.tsx` | 27.0 KB | 576 | `5c4ca12` (2026-11-27) |
| `src/components/Views/Arcade/ChronoTimelineGame.tsx` | 13.2 KB | 318 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/ConstituentAssemblyRPG.tsx` | 33.6 KB | 700 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/ConstitutionalConnectionsGame.tsx` | 18.8 KB | 488 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/ConstitutionalEscapeRoom.tsx` | 46.3 KB | 1008 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/ConstitutionBenchMootSimulator.tsx` | 32.6 KB | 725 | `5c4ca12` (2026-11-27) |
| `src/components/Views/Arcade/CurriculumOdysseyGame.tsx` | 67.6 KB | 1554 | `8a3a645` (2026-11-26) |
| `src/components/Views/Arcade/LexSamvidhanMysteryGame.tsx` | 27.0 KB | 588 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/SeventhScheduleSortGame.tsx` | 18.4 KB | 443 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/TrapBusterGame.tsx` | 15.9 KB | 364 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/UltraViresSwipeGame.tsx` | 18.8 KB | 464 | `1c6aefb` (2026-11-24) |
| `src/components/Views/Arcade/WritsEmergencyRoom.tsx` | 12.9 KB | 322 | `1c6aefb` (2026-11-24) |

### `src/components/Views/ArticleMastery` (1 file)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/components/Views/ArticleMastery/ArticleMasteryLab.tsx` | 42.3 KB | 853 | `e4d5718` (2026-11-21) |

### `src/context` (2 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/context/FocusTimerContext.tsx` | 6.4 KB | 214 | `c7444b5` (2026-11-28) |
| `src/context/ThemeContext.tsx` | 7.0 KB | 204 | `9f98ad9` (2026-11-29) |

### `src/data` (82 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/allConstitutionArticlesCatalog.json` | 173.6 KB | 4648 | `3db5394` (2026-11-16) |
| `src/data/allIndiaJudicialTopics.ts` | 15.5 KB | 291 | `a025b61` (2026-11-19) |
| `src/data/amendmentDiffsData.ts` | 39.9 KB | 459 | `3db5394` (2026-11-16) |
| `src/data/amendmentsData.ts` | 101.9 KB | 1413 | `3ce9f3d` (2026-11-18) |
| `src/data/articleBlitzData.ts` | 72.3 KB | 1487 | `0eb89c2` (2026-11-26) |
| `src/data/articleExamIntelData.ts` | 56.2 KB | 830 | `3d89178` (2026-11-22) |
| `src/data/articlesMasterData.ts` | 33.1 KB | 175 | `e3546e4` (2026-11-14) |
| `src/data/benchSimulatorData.ts` | 23.1 KB | 469 | `7aac50b` (2026-11-19) |
| `src/data/blueprintsTrack1Rights.ts` | 68.2 KB | 1185 | `7e1bea1` (2026-11-25) |
| `src/data/blueprintsTrack2ExecParl.ts` | 69.6 KB | 1152 | `7e1bea1` (2026-11-25) |
| `src/data/blueprintsTrack3Judiciary.ts` | 77.8 KB | 1230 | `7e1bea1` (2026-11-25) |
| `src/data/blueprintsTrack4Federal.ts` | 83.0 KB | 1251 | `7e1bea1` (2026-11-25) |
| `src/data/blueprintsTrack5Bodies.ts` | 89.6 KB | 1272 | `7e1bea1` (2026-11-25) |
| `src/data/caseLawsDetailedData.ts` | 242.1 KB | 2375 | `be9957e` (2026-11-26) |
| `src/data/chronoTimelineData.ts` | 16.9 KB | 390 | `65aac87` (2026-11-24) |
| `src/data/commissionsData.ts` | 14.2 KB | 211 | `d504081` (2026-11-22) |
| `src/data/comparativeData.ts` | 8.3 KB | 200 | `3c486dd` (2026-11-13) |
| `src/data/conceptWebData.ts` | 40.1 KB | 879 | `ec161ca` (2026-11-25) |
| `src/data/constituentAssemblyRpgData.ts` | 55.3 KB | 1104 | `1f02703` (2026-11-22) |
| `src/data/constitutionalBodiesData.ts` | 33.7 KB | 458 | `7dd169f` (2026-11-22) |
| `src/data/constitutionalConnectionsData.ts` | 7.3 KB | 166 | `d72bea9` (2026-11-23) |
| `src/data/curriculumOdysseyData.ts` | 35.7 KB | 639 | `9d5f7c9` (2026-11-25) |
| `src/data/dailyWorkoutData.ts` | 16.6 KB | 294 | `76d187c` (2026-11-20) |
| `src/data/deadlinesData.ts` | 15.9 KB | 270 | `3d89178` (2026-11-22) |
| `src/data/doctrinesData.ts` | 28.0 KB | 243 | `c4ae501` (2026-11-17) |
| `src/data/escapeRoomData.ts` | 14.1 KB | 356 | `01f8d5d` (2026-11-22) |
| `src/data/examTrendsData.ts` | 67.3 KB | 1117 | `59d7a9d` (2026-11-22) |
| `src/data/fastTrackHacksData.ts` | 93.8 KB | 1573 | `0eb89c2` (2026-11-26) |
| `src/data/federalRelationsData.ts` | 15.5 KB | 186 | `ea98297` (2026-11-22) |
| `src/data/forensicVocabularyData.ts` | 19.1 KB | 314 | `b351247` (2026-11-15) |
| `src/data/highYieldAmendmentsData.ts` | 22.7 KB | 376 | `ea98297` (2026-11-22) |
| `src/data/hindiArticleMeanings.ts` | 684 B | 19 | `8a3a645` (2026-11-26) |
| `src/data/introConclusionHooksData.ts` | 10.7 KB | 142 | `d504081` (2026-11-22) |
| `src/data/judgmentLabData.ts` | 75.6 KB | 1097 | `0eb89c2` (2026-11-26) |
| `src/data/judgmentsData.ts` | 8.1 KB | 112 | `3c486dd` (2026-11-13) |
| `src/data/legalDictionaryData.ts` | 239.6 KB | 2159 | `f3c4d68` (2026-11-14) |
| `src/data/lexSamvidhanData.ts` | 37.1 KB | 575 | `1f02703` (2026-11-22) |
| `src/data/mainsQuestionsData.ts` | 591 B | 17 | `4594a72` (2026-11-22) |
| `src/data/majoritiesData.ts` | 22.6 KB | 375 | `3d89178` (2026-11-22) |
| `src/data/mootCourtData.ts` | 18.6 KB | 364 | `1f02703` (2026-11-22) |
| `src/data/moreArticleExamIntelData.ts` | 74.7 KB | 1109 | `3d89178` (2026-11-22) |
| `src/data/navigationData.tsx` | 6.9 KB | 104 | `b1c3ef9` (2026-11-28) |
| `src/data/negativeMarkingSimulatorData.ts` | 50.3 KB | 830 | `3d89178` (2026-11-22) |
| `src/data/part10TribalData.ts` | 7.7 KB | 86 | `4fb3dbf` (2026-11-14) |
| `src/data/part11FederalData.ts` | 27.7 KB | 353 | `eae5768` (2026-11-13) |
| `src/data/part12FinanceData.ts` | 25.2 KB | 318 | `eae5768` (2026-11-13) |
| `src/data/part13TradeData.ts` | 8.2 KB | 95 | `4fb3dbf` (2026-11-14) |
| `src/data/part14aTribunalsData.ts` | 8.5 KB | 88 | `4fb3dbf` (2026-11-14) |
| `src/data/part14ServicesData.ts` | 19.5 KB | 241 | `eae5768` (2026-11-13) |
| `src/data/part15ElectionsData.ts` | 15.5 KB | 176 | `e365e73` (2026-11-14) |
| `src/data/part16ClassesData.ts` | 18.0 KB | 189 | `4fb3dbf` (2026-11-14) |
| `src/data/part17LanguageData.ts` | 14.4 KB | 165 | `e365e73` (2026-11-14) |
| `src/data/part18EmergencyData.ts` | 24.5 KB | 275 | `eae5768` (2026-11-13) |
| `src/data/part19MiscData.ts` | 17.2 KB | 165 | `4fb3dbf` (2026-11-14) |
| `src/data/part1TerritoryData.ts` | 13.0 KB | 157 | `e365e73` (2026-11-14) |
| `src/data/part20AmendmentData.ts` | 6.4 KB | 68 | `eae5768` (2026-11-13) |
| `src/data/part21SpecialData.ts` | 15.6 KB | 174 | `eae5768` (2026-11-13) |
| `src/data/part22ClosingData.ts` | 12.2 KB | 133 | `4fb3dbf` (2026-11-14) |
| `src/data/part2CitizenshipData.ts` | 20.6 KB | 245 | `e365e73` (2026-11-14) |
| `src/data/part3FundamentalRightsData.ts` | 94.5 KB | 1221 | `a859fb4` (2026-11-14) |
| `src/data/part4aDutiesData.ts` | 7.0 KB | 96 | `e365e73` (2026-11-14) |
| `src/data/part4DPSPData.ts` | 54.6 KB | 695 | `a423d55` (2026-11-13) |
| `src/data/part5UnionData.ts` | 99.2 KB | 1170 | `e3546e4` (2026-11-14) |
| `src/data/part6StatesData.ts` | 44.4 KB | 537 | `a859fb4` (2026-11-14) |
| `src/data/part8UTsData.ts` | 9.7 KB | 108 | `4fb3dbf` (2026-11-14) |
| `src/data/part9aMunicipalitiesData.ts` | 12.6 KB | 148 | `4fb3dbf` (2026-11-14) |
| `src/data/part9LocalGovernanceData.ts` | 17.8 KB | 219 | `e365e73` (2026-11-14) |
| `src/data/partsData.ts` | 44.6 KB | 740 | `4fb3dbf` (2026-11-14) |
| `src/data/preambleData.ts` | 6.9 KB | 121 | `3c486dd` (2026-11-13) |
| `src/data/precedentClashesData.ts` | 380.7 KB | 5581 | `be9957e` (2026-11-26) |
| `src/data/precedentLineagesData.ts` | 17.2 KB | 296 | `d003041` (2026-11-20) |
| `src/data/pyqData.ts` | 1.1 KB | 39 | `ea3d899` (2026-11-16) |
| `src/data/quizData.ts` | 40.3 KB | 725 | `0eb89c2` (2026-11-26) |
| `src/data/realCaseStoriesData.ts` | 161.9 KB | 1389 | `75be064` (2026-11-19) |
| `src/data/schedulesData.ts` | 10.5 KB | 189 | `3c486dd` (2026-11-13) |
| `src/data/seventhScheduleSortData.ts` | 11.9 KB | 341 | `65aac87` (2026-11-24) |
| `src/data/socraticTutorData.ts` | 38.6 KB | 619 | `326e167` (2026-11-22) |
| `src/data/trapBusterData.ts` | 54.8 KB | 948 | `0eb89c2` (2026-11-26) |
| `src/data/ultraViresSwipeData.ts` | 51.2 KB | 958 | `0eb89c2` (2026-11-26) |
| `src/data/visualBlueprintsTypes.ts` | 985 B | 47 | `7e1bea1` (2026-11-25) |
| `src/data/writsEmergencyData.ts` | 10.8 KB | 164 | `7aac50b` (2026-11-19) |
| `src/data/writsEmergencyMatrixData.ts` | 19.2 KB | 317 | `ea98297` (2026-11-22) |

### `src/data/bootcamp` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/articleLookup.ts` | 4.0 KB | 112 | `7a96362` (2026-11-14) |
| `src/data/bootcamp/bootcampLinks.ts` | 19.4 KB | 387 | `58746c9` (2026-11-14) |
| `src/data/bootcamp/bootcampTypes.ts` | 2.3 KB | 98 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/days11to15.ts` | 48.9 KB | 461 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/days1to5.ts` | 49.5 KB | 465 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/days6to10.ts` | 49.7 KB | 464 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/index.ts` | 785 B | 25 | `6de8c28` (2026-11-15) |

### `src/data/bootcamp/day1` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day1/day1CaseStudies.ts` | 56.4 KB | 741 | `6de8c28` (2026-11-15) |
| `src/data/bootcamp/day1/day1McqsRound1.ts` | 31.1 KB | 605 | `6de8c28` (2026-11-15) |
| `src/data/bootcamp/day1/day1McqsRound2.ts` | 36.5 KB | 605 | `6de8c28` (2026-11-15) |
| `src/data/bootcamp/day1/day1McqsRound3.ts` | 37.6 KB | 727 | `6de8c28` (2026-11-15) |
| `src/data/bootcamp/day1/day1McqsRound4.ts` | 30.2 KB | 605 | `6de8c28` (2026-11-15) |
| `src/data/bootcamp/day1/day1McqsRound5.ts` | 46.7 KB | 605 | `6de8c28` (2026-11-15) |
| `src/data/bootcamp/day1/index.ts` | 769 B | 25 | `6de8c28` (2026-11-15) |

### `src/data/bootcamp/day10` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day10/day10CaseStudies.ts` | 87.2 KB | 929 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/day10/day10McqsRound1.ts` | 31.1 KB | 565 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/day10/day10McqsRound2.ts` | 38.4 KB | 565 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/day10/day10McqsRound3.ts` | 39.5 KB | 565 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/day10/day10McqsRound4.ts` | 32.4 KB | 565 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/day10/day10McqsRound5.ts` | 49.0 KB | 565 | `2096e89` (2026-11-15) |
| `src/data/bootcamp/day10/index.ts` | 761 B | 25 | `2096e89` (2026-11-15) |

### `src/data/bootcamp/day11` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day11/day11CaseStudies.ts` | 87.5 KB | 923 | `f88f557` (2026-11-15) |
| `src/data/bootcamp/day11/day11McqsRound1.ts` | 30.8 KB | 565 | `f88f557` (2026-11-15) |
| `src/data/bootcamp/day11/day11McqsRound2.ts` | 40.3 KB | 565 | `f88f557` (2026-11-15) |
| `src/data/bootcamp/day11/day11McqsRound3.ts` | 41.1 KB | 565 | `f88f557` (2026-11-15) |
| `src/data/bootcamp/day11/day11McqsRound4.ts` | 33.4 KB | 565 | `f88f557` (2026-11-15) |
| `src/data/bootcamp/day11/day11McqsRound5.ts` | 50.9 KB | 565 | `f88f557` (2026-11-15) |
| `src/data/bootcamp/day11/index.ts` | 761 B | 25 | `f88f557` (2026-11-15) |

### `src/data/bootcamp/day12` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day12/day12CaseStudies.ts` | 89.7 KB | 975 | `4c05d96` (2026-11-15) |
| `src/data/bootcamp/day12/day12McqsRound1.ts` | 38.6 KB | 565 | `4c05d96` (2026-11-15) |
| `src/data/bootcamp/day12/day12McqsRound2.ts` | 42.6 KB | 565 | `4c05d96` (2026-11-15) |
| `src/data/bootcamp/day12/day12McqsRound3.ts` | 45.8 KB | 565 | `4c05d96` (2026-11-15) |
| `src/data/bootcamp/day12/day12McqsRound4.ts` | 37.6 KB | 565 | `4c05d96` (2026-11-15) |
| `src/data/bootcamp/day12/day12McqsRound5.ts` | 55.1 KB | 565 | `4c05d96` (2026-11-15) |
| `src/data/bootcamp/day12/index.ts` | 761 B | 25 | `4c05d96` (2026-11-15) |

### `src/data/bootcamp/day13` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day13/day13CaseStudies.ts` | 84.6 KB | 975 | `ece9ca8` (2026-11-15) |
| `src/data/bootcamp/day13/day13McqsRound1.ts` | 33.6 KB | 565 | `ece9ca8` (2026-11-15) |
| `src/data/bootcamp/day13/day13McqsRound2.ts` | 40.1 KB | 565 | `ece9ca8` (2026-11-15) |
| `src/data/bootcamp/day13/day13McqsRound3.ts` | 45.0 KB | 565 | `ece9ca8` (2026-11-15) |
| `src/data/bootcamp/day13/day13McqsRound4.ts` | 36.7 KB | 565 | `ece9ca8` (2026-11-15) |
| `src/data/bootcamp/day13/day13McqsRound5.ts` | 54.9 KB | 565 | `ece9ca8` (2026-11-15) |
| `src/data/bootcamp/day13/index.ts` | 761 B | 25 | `ece9ca8` (2026-11-15) |

### `src/data/bootcamp/day14` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day14/day14CaseStudies.ts` | 84.3 KB | 937 | `1022b50` (2026-11-15) |
| `src/data/bootcamp/day14/day14McqsRound1.ts` | 39.9 KB | 565 | `1022b50` (2026-11-15) |
| `src/data/bootcamp/day14/day14McqsRound2.ts` | 40.8 KB | 565 | `1022b50` (2026-11-15) |
| `src/data/bootcamp/day14/day14McqsRound3.ts` | 42.0 KB | 565 | `1022b50` (2026-11-15) |
| `src/data/bootcamp/day14/day14McqsRound4.ts` | 31.0 KB | 565 | `1022b50` (2026-11-15) |
| `src/data/bootcamp/day14/day14McqsRound5.ts` | 56.1 KB | 565 | `1022b50` (2026-11-15) |
| `src/data/bootcamp/day14/index.ts` | 761 B | 25 | `1022b50` (2026-11-15) |

### `src/data/bootcamp/day15` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day15/day15CaseStudies.ts` | 96.6 KB | 951 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/day15/day15McqsRound1.ts` | 37.2 KB | 565 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/day15/day15McqsRound2.ts` | 42.3 KB | 565 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/day15/day15McqsRound3.ts` | 41.9 KB | 565 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/day15/day15McqsRound4.ts` | 40.2 KB | 565 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/day15/day15McqsRound5.ts` | 52.5 KB | 565 | `5eba82b` (2026-11-15) |
| `src/data/bootcamp/day15/index.ts` | 761 B | 25 | `5eba82b` (2026-11-15) |

### `src/data/bootcamp/day2` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day2/day2CaseStudies.ts` | 79.4 KB | 937 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/day2/day2McqsRound1.ts` | 34.5 KB | 605 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/day2/day2McqsRound2.ts` | 40.6 KB | 605 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/day2/day2McqsRound3.ts` | 45.7 KB | 605 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/day2/day2McqsRound4.ts` | 37.5 KB | 605 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/day2/day2McqsRound5.ts` | 50.0 KB | 605 | `f4b0190` (2026-11-15) |
| `src/data/bootcamp/day2/index.ts` | 769 B | 25 | `f4b0190` (2026-11-15) |

### `src/data/bootcamp/day3` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day3/day3CaseStudies.ts` | 82.5 KB | 931 | `54059a6` (2026-11-15) |
| `src/data/bootcamp/day3/day3McqsRound1.ts` | 34.0 KB | 605 | `54059a6` (2026-11-15) |
| `src/data/bootcamp/day3/day3McqsRound2.ts` | 41.1 KB | 605 | `54059a6` (2026-11-15) |
| `src/data/bootcamp/day3/day3McqsRound3.ts` | 41.7 KB | 605 | `54059a6` (2026-11-15) |
| `src/data/bootcamp/day3/day3McqsRound4.ts` | 35.0 KB | 605 | `54059a6` (2026-11-15) |
| `src/data/bootcamp/day3/day3McqsRound5.ts` | 52.0 KB | 605 | `54059a6` (2026-11-15) |
| `src/data/bootcamp/day3/index.ts` | 769 B | 25 | `54059a6` (2026-11-15) |

### `src/data/bootcamp/day4` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day4/day4CaseStudies.ts` | 75.0 KB | 927 | `02e0b69` (2026-11-15) |
| `src/data/bootcamp/day4/day4McqsRound1.ts` | 37.5 KB | 605 | `02e0b69` (2026-11-15) |
| `src/data/bootcamp/day4/day4McqsRound2.ts` | 39.9 KB | 605 | `02e0b69` (2026-11-15) |
| `src/data/bootcamp/day4/day4McqsRound3.ts` | 42.0 KB | 605 | `02e0b69` (2026-11-15) |
| `src/data/bootcamp/day4/day4McqsRound4.ts` | 40.2 KB | 605 | `02e0b69` (2026-11-15) |
| `src/data/bootcamp/day4/day4McqsRound5.ts` | 54.1 KB | 605 | `02e0b69` (2026-11-15) |
| `src/data/bootcamp/day4/index.ts` | 769 B | 25 | `02e0b69` (2026-11-15) |

### `src/data/bootcamp/day5` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day5/day5CaseStudies.ts` | 72.4 KB | 928 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/day5/day5McqsRound1.ts` | 36.2 KB | 605 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/day5/day5McqsRound2.ts` | 38.0 KB | 605 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/day5/day5McqsRound3.ts` | 39.2 KB | 605 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/day5/day5McqsRound4.ts` | 34.5 KB | 605 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/day5/day5McqsRound5.ts` | 49.8 KB | 605 | `3256fe4` (2026-11-15) |
| `src/data/bootcamp/day5/index.ts` | 769 B | 25 | `3256fe4` (2026-11-15) |

### `src/data/bootcamp/day6` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day6/day6CaseStudies.ts` | 86.6 KB | 933 | `406b8e0` (2026-11-15) |
| `src/data/bootcamp/day6/day6McqsRound1.ts` | 32.8 KB | 605 | `406b8e0` (2026-11-15) |
| `src/data/bootcamp/day6/day6McqsRound2.ts` | 41.1 KB | 605 | `406b8e0` (2026-11-15) |
| `src/data/bootcamp/day6/day6McqsRound3.ts` | 43.4 KB | 605 | `406b8e0` (2026-11-15) |
| `src/data/bootcamp/day6/day6McqsRound4.ts` | 36.4 KB | 605 | `406b8e0` (2026-11-15) |
| `src/data/bootcamp/day6/day6McqsRound5.ts` | 53.4 KB | 605 | `406b8e0` (2026-11-15) |
| `src/data/bootcamp/day6/index.ts` | 769 B | 25 | `406b8e0` (2026-11-15) |

### `src/data/bootcamp/day7` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day7/day7CaseStudies.ts` | 81.9 KB | 925 | `6b562e3` (2026-11-15) |
| `src/data/bootcamp/day7/day7McqsRound1.ts` | 34.6 KB | 605 | `6b562e3` (2026-11-15) |
| `src/data/bootcamp/day7/day7McqsRound2.ts` | 43.7 KB | 605 | `6b562e3` (2026-11-15) |
| `src/data/bootcamp/day7/day7McqsRound3.ts` | 44.2 KB | 605 | `6b562e3` (2026-11-15) |
| `src/data/bootcamp/day7/day7McqsRound4.ts` | 37.0 KB | 605 | `6b562e3` (2026-11-15) |
| `src/data/bootcamp/day7/day7McqsRound5.ts` | 51.9 KB | 605 | `6b562e3` (2026-11-15) |
| `src/data/bootcamp/day7/index.ts` | 769 B | 25 | `6b562e3` (2026-11-15) |

### `src/data/bootcamp/day8` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day8/day8CaseStudies.ts` | 83.4 KB | 916 | `ff408a1` (2026-11-15) |
| `src/data/bootcamp/day8/day8McqsRound1.ts` | 38.4 KB | 565 | `ff408a1` (2026-11-15) |
| `src/data/bootcamp/day8/day8McqsRound2.ts` | 48.6 KB | 565 | `ff408a1` (2026-11-15) |
| `src/data/bootcamp/day8/day8McqsRound3.ts` | 43.4 KB | 565 | `ff408a1` (2026-11-15) |
| `src/data/bootcamp/day8/day8McqsRound4.ts` | 37.2 KB | 565 | `ff408a1` (2026-11-15) |
| `src/data/bootcamp/day8/day8McqsRound5.ts` | 59.1 KB | 565 | `ff408a1` (2026-11-15) |
| `src/data/bootcamp/day8/index.ts` | 737 B | 25 | `ff408a1` (2026-11-15) |

### `src/data/bootcamp/day9` (7 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/bootcamp/day9/day9CaseStudies.ts` | 88.1 KB | 933 | `4f121c2` (2026-11-15) |
| `src/data/bootcamp/day9/day9McqsRound1.ts` | 39.5 KB | 565 | `4f121c2` (2026-11-15) |
| `src/data/bootcamp/day9/day9McqsRound2.ts` | 44.6 KB | 565 | `4f121c2` (2026-11-15) |
| `src/data/bootcamp/day9/day9McqsRound3.ts` | 40.9 KB | 565 | `4f121c2` (2026-11-15) |
| `src/data/bootcamp/day9/day9McqsRound4.ts` | 38.5 KB | 565 | `4f121c2` (2026-11-15) |
| `src/data/bootcamp/day9/day9McqsRound5.ts` | 53.5 KB | 565 | `4f121c2` (2026-11-15) |
| `src/data/bootcamp/day9/index.ts` | 737 B | 25 | `4f121c2` (2026-11-15) |

### `src/data/hindiMeanings` (4 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/hindiMeanings/batch1.ts` | 77.2 KB | 508 | `8a3a645` (2026-11-26) |
| `src/data/hindiMeanings/batch2.ts` | 75.3 KB | 505 | `8a3a645` (2026-11-26) |
| `src/data/hindiMeanings/batch3.ts` | 68.2 KB | 525 | `8a3a645` (2026-11-26) |
| `src/data/hindiMeanings/batch4.ts` | 79.3 KB | 505 | `8a3a645` (2026-11-26) |

### `src/data/mains` (5 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/mains/mainsBatch1.ts` | 107.0 KB | 1369 | `46802c4` (2026-11-19) |
| `src/data/mains/mainsBatch2.ts` | 139.3 KB | 1773 | `46802c4` (2026-11-19) |
| `src/data/mains/mainsBatch3.ts` | 170.0 KB | 2111 | `96d143e` (2026-11-19) |
| `src/data/mains/mainsBatch4.ts` | 155.0 KB | 1831 | `96d143e` (2026-11-19) |
| `src/data/mains/mainsBatch5.ts` | 197.0 KB | 2029 | `f993edf` (2026-11-26) |

### `src/data/pyqs` (4 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/data/pyqs/pyq2014.ts` | 39.5 KB | 446 | `e401e54` (2026-11-14) |
| `src/data/pyqs/pyq2018.ts` | 38.1 KB | 429 | `e401e54` (2026-11-14) |
| `src/data/pyqs/pyq2022.ts` | 40.3 KB | 437 | `e401e54` (2026-11-14) |
| `src/data/pyqs/pyq2023.ts` | 7.8 KB | 110 | `ea3d899` (2026-11-16) |

### `src/lib` (1 file)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/lib/motionTokens.ts` | 3.8 KB | 167 | `5a91b93` (2026-11-26) |

### `src/services` (15 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/services/answerEvaluatorService.ts` | 15.2 KB | 375 | `5bbabe8` (2026-11-19) |
| `src/services/arcadeAudioService.ts` | 6.1 KB | 218 | `d72bea9` (2026-11-23) |
| `src/services/articleMasteryService.ts` | 13.0 KB | 366 | `e4d5718` (2026-11-21) |
| `src/services/bareActService.ts` | 11.0 KB | 297 | `8a3a645` (2026-11-26) |
| `src/services/caseStoryService.ts` | 3.3 KB | 97 | `75be064` (2026-11-19) |
| `src/services/dictionaryService.ts` | 6.4 KB | 196 | `b351247` (2026-11-15) |
| `src/services/flashcardPinStore.ts` | 2.8 KB | 87 | `3ce9f3d` (2026-11-18) |
| `src/services/flashcardService.ts` | 91.0 KB | 2180 | `3ce9f3d` (2026-11-18) |
| `src/services/judicialCareerService.ts` | 20.2 KB | 683 | `b1c3ef9` (2026-11-28) |
| `src/services/mistakesService.ts` | 2.7 KB | 109 | `a058cc1` (2026-11-16) |
| `src/services/progressVaultService.ts` | 7.9 KB | 275 | `f697564` (2026-11-26) |
| `src/services/readinessIndexService.ts` | 97.4 KB | 1858 | `9f98ad9` (2026-11-29) |
| `src/services/speechService.ts` | 2.7 KB | 107 | `ea3d899` (2026-11-16) |
| `src/services/studyActivityService.ts` | 5.7 KB | 185 | `b1c3ef9` (2026-11-28) |
| `src/services/tileMatcherGameService.ts` | 51.7 KB | 1375 | `fc1ea4c` (2026-11-16) |

### `src/types` (3 files)

| File | Size | Lines | Last Commit |
| :--- | ---: | ---: | :--- |
| `src/types/constitution.ts` | 2.8 KB | 130 | `102e41a` (2026-11-29) |
| `src/types/dictionary.ts` | 341 B | 11 | `650124e` (2026-11-14) |
| `src/types/mainsQuestionTypes.ts` | 3.0 KB | 100 | `4594a72` (2026-11-22) |

<!-- AUTO:FILES:END -->

---

## Complete Git Commit History

<!-- AUTO:COMMITS:START -->
> Complete git history (**155** commits, newest first).

| # | Date | Commit | Files | Summary |
| ---: | :--- | :--- | ---: | :--- |
| 155 | 2026-11-29 | `9f98ad9` | 4 | fix: zero out starter bookmarks, workout streak & CRI baseline for fresh visitors |
| 154 | 2026-11-29 | `6bc64ad` | 5 | fix: mobile 390px layout polish for ThemeSelector, DailyWorkout, StudyTime & PreambleSVG |
| 153 | 2026-11-29 | `102e41a` | 5 | feat: add 6 dark/light mono themes and Bitcount Single, Patrick Hand, Alata fonts |
| 152 | 2026-11-28 | `b1c3ef9` | 8 | chore: pre-deploy audit - zero out starter stats and remove orphaned files |
| 151 | 2026-11-28 | `4922dd0` | 5 | feat: add 5 tactile UI micro-animations across Articles, Vault, and Mistakes |
| 150 | 2026-11-28 | `8db2378` | 4 | feat: add hover HeaderFocusPopover and remove redundant corner widget |
| 149 | 2026-11-28 | `c7444b5` | 7 | feat: replace 3D candle/hourglass with 8-rhythm 7x7 Dot-Matrix Focus Studio & pills |
| 148 | 2026-11-28 | `fa4d58c` | 5 | polish: make 3D hourglass and header candle smaller and fixed in place |
| 147 | 2026-11-28 | `2b50f8f` | 5 | feat: use 3D Sand Hourglass in FocusTimerView and add mini candle to Header |
| 146 | 2026-11-28 | `3a7133b` | 4 | feat: replace floating corner widget with 3D Three.js Sand Hourglass |
| 145 | 2026-11-28 | `bb726be` | 6 | feat: add 1-inch floating lower-right Three.js focus candle pop-up |
| 144 | 2026-11-28 | `14299dd` | 9 | feat: add Three.js Focus Timer & Pomodoro with animated burning candle, flames, and fumes |
| 143 | 2026-11-28 | `fda46bc` | 2 | docs: add frontend themes, fonts, and motion system specs to README.md |
| 142 | 2026-11-28 | `507a55a` | 2 | docs: add complete SAMVIDHAN architecture & BNSS/BNS/BSA blueprint to README.md |
| 141 | 2026-11-27 | `d6b9ff6` | 2 | feat: make 25 Parts article cards collapsible tiles with Jump to Practice |
| 140 | 2026-11-27 | `7bbd76a` | 2 | feat: add Assertion & Reasoning questions to Chapter Comprehension Lab |
| 139 | 2026-11-27 | `d71f1fd` | 3 | feat: add chapter comprehension, fill-in-the-blanks, and true/false lab after case studies |
| 138 | 2026-11-27 | `5c4ca12` | 11 | fix: sync 118/125 UI counts and migrate 418 dark-only classes to theme variables |
| 137 | 2026-11-27 | `dbf046c` | 13 | feat: roll out editorial hover cards, sliding controls, live telemetry, and clean inline headers |
| 136 | 2026-11-27 | `78d0908` | 8 | feat: add editorial card animations, study telemetry, streak matrix, and up-next queue |
| 135 | 2026-11-27 | `f896449` | 3 | fix: fix 25 Parts alignment and eliminate SVG vector-node hover flicker |
| 134 | 2026-11-27 | `c87eb51` | 29 | fix: remove fixed min-w on VectorDiagrams SVGs for responsive split-screen scaling |
| 133 | 2026-11-26 | `2d653a6` | 29 | feat: add 200 case studies for each of the 25 Constitutional Parts (5,200 total) |
| 132 | 2026-11-26 | `957f8a4` | 18 | feat: expand Bootcamp to 200 case studies per chapter (3,000 total) via lazy JSON packs |
| 131 | 2026-11-26 | `0eb89c2` | 7 | feat: 5x expand practice decks, judiciary judgment labs, and memory shortcuts |
| 130 | 2026-11-26 | `be9957e` | 4 | feat: add Judiciary POV landmark cases, 2024 clashes, and constitutional judgment labs |
| 129 | 2026-11-26 | `5a91b93` | 8 | feat: extend spring animations, 3D flashcard flips, and layoutId pills across core views |
| 128 | 2026-11-26 | `f697564` | 15 | feat: add animated chakra & motif watermarks, vault odyssey sync, bilingual revision, and PWA v2 |
| 127 | 2026-11-26 | `d52bceb` | 3 | feat: add closed-loop Fix Weakest Part targeted remediation in Readiness Index |
| 126 | 2026-11-26 | `f993edf` | 5 | perf: split bootcamp chunks and add 39-check Playwright smoke suite |
| 125 | 2026-11-26 | `8a3a645` | 33 | feat: add spring animations, fix split-screen overflow, and add easy Hindi meanings for all 505 articles |
| 124 | 2026-11-25 | `9d5f7c9` | 6 | feat(arcade): add Samvidhan Odyssey curriculum-planned memory campaign |
| 123 | 2026-11-25 | `7e1bea1` | 10 | feat(visuals): scale Visual Law Lab to 100 interactive constitutional SVGs |
| 122 | 2026-11-25 | `ec161ca` | 18 | feat(visuals): add 10 constitutional SVG explainers and overhaul Knowledge Graphs |
| 121 | 2026-11-25 | `7818b65` | 3 | refactor(nav): reorganize left menu into 5 progressive study tracks with distinct icons and zero truncation |
| 120 | 2026-11-25 | `2d26b6d` | 6 | feat(ui): activate categorized left sidebar rail at split-screen widths (768px+) |
| 119 | 2026-11-25 | `d16ebbd` | 12 | feat(ui): modernize workbench shell, categorized rail & study bento overview |
| 118 | 2026-11-25 | `733568c` | 3 | feat(readiness): add 10-block syllabus heatmap, prelims negative marking risk engine & 15-min weakest link workout |
| 117 | 2026-11-24 | `1c6aefb` | 15 | style(arcade): purge yellow gradients and amber CTAs across all arcade games in favor of editorial monochrome |
| 116 | 2026-11-24 | `65aac87` | 7 | feat(arcade): add ChronoTimeline and 7th Schedule Speed Sorter memory games |
| 115 | 2026-11-23 | `3da36ab` | 11 | style(arcade): purge emojis across views, compress scorecard chips and connections tiles into minimalist design |
| 114 | 2026-11-23 | `2c1134d` | 4 | style(arcade): streamline into minimalist aesthetic with small tiles and quiet tabs |
| 113 | 2026-11-23 | `cfec2e4` | 3 | style(arcade): make connections tiles and ultra vires cards compact and aesthetic |
| 112 | 2026-11-23 | `d72bea9` | 10 | feat(arcade): add Constitutional Connections 4x4 and Ultra Vires 60s Swipe Drill for daily concept mastery |
| 111 | 2026-11-22 | `326e167` | 7 | feat(socratic): add Socratic Constitutional Cross-Examiner with 6 paradox tracks and fallacy detector |
| 110 | 2026-11-22 | `1f02703` | 9 | feat(arcade): add 5-Judge Moot Court, Assembly 1946 RPG, and LexSamvidhan games |
| 109 | 2026-11-22 | `01f8d5d` | 5 | feat(arcade): add Game 1 Constitutional Escape Room (Vault of Article 368) |
| 108 | 2026-11-22 | `59d7a9d` | 3 | feat: expand exam trends vault with Bihar, Rajasthan, and MP state judicial papers |
| 107 | 2026-11-22 | `1c87fc9` | 5 | feat: add exam-specific 10-year trend analysis and PYQ target drill |
| 106 | 2026-11-22 | `d504081` | 4 | feat(mains): add model diff, commissions vault, hook generator, UPSC printable booklet, and exam sprint mode |
| 105 | 2026-11-22 | `4594a72` | 5 | feat(mains): add Batch 5 (25 questions) and revamp Mains Writing Lab into 125-question IRAC & automated rubric evaluation suite |
| 104 | 2026-11-22 | `3d89178` | 12 | feat(exam): add Majorities Lab, Deadlines Matrix, 50-Q Negative Marking Simulator, and expanded 35+ article intel |
| 103 | 2026-11-22 | `ea98297` | 10 | feat(exam): deploy Writs & Emergency Matrix, 7th Schedule Relations, and Top 25 Amendments labs |
| 102 | 2026-11-22 | `4aacf53` | 1 | docs: sync PROJECT_LOG for commit 7dd169f |
| 101 | 2026-11-22 | `7dd169f` | 8 | feat(exam-intel): add Exam PYQs & Traps tab and Constitutional vs Statutory Bodies Matrix Lab |
| 100 | 2026-11-21 | `e4d5718` | 6 | feat(article-mastery): add dedicated 395 Articles Mastery Lab with Memory Wall, Active Recall Drills, and Symmetry Gym |
| 99 | 2026-11-21 | `525b7c3` | 3 | feat(precedent-clash): complete 100 landmark battles milestone |
| 98 | 2026-11-21 | `e44d926` | 3 | feat(precedent-clash): expand to 80 landmark battles |
| 97 | 2026-11-21 | `bf05f7d` | 3 | feat(precedent-clash): expand to 60 landmark battles |
| 96 | 2026-11-21 | `f0a81f6` | 4 | feat(precedent-clash): expand to 40 landmark battles (Batch 2) and add thematic pillar ribbon |
| 95 | 2026-11-21 | `5f5af69` | 4 | feat(precedent-clash): expand to 25 verified landmark battles with Indra Sawhney, R.C. Cooper, Ramachandra Rao, Jarnail Singh, and Jallikattu |
| 94 | 2026-11-21 | `c24f272` | 3 | feat(precedent-clash): expand to 20 landmark battles with Second Judges, ADM Burial, S.R. Bommai, I.R. Coelho, and Bengal Immunity |
| 93 | 2026-11-21 | `2c37176` | 4 | feat(precedent-clash): add 5 landmark battles (ADR, Shayara Bano, Sabarimala, NJAC, Subhash Desai) and dynamic filters |
| 92 | 2026-11-21 | `5294c7c` | 3 | style(precedent-clash): optimize layout density, eliminate vertical whitespace, and enable side-by-side split screen |
| 91 | 2026-11-21 | `d32e8e2` | 6 | style: harmonize UI across Precedent Clash, Speed Hacks, Arcade, and Spotlight Search |
| 90 | 2026-11-21 | `003e2d2` | 7 | feat: enable direct node click-to-open and cross-module deep linking for Knowledge Graphs |
| 89 | 2026-11-21 | `98ed436` | 1 | docs(log): sync PROJECT_LOG.md with commit 35dec72 |
| 88 | 2026-11-21 | `35dec72` | 3 | refactor(graph): remove all gradient fog and glow filters from Knowledge Graph canvas |
| 87 | 2026-11-21 | `a7f7831` | 1 | docs(log): sync PROJECT_LOG.md with color hierarchy refactor |
| 86 | 2026-11-21 | `0d4bd48` | 4 | refactor(ui): streamline color hierarchy and restrict color accents to key statutory words |
| 85 | 2026-11-20 | `718f0ba` | 1 | docs: sync PROJECT_LOG for commit 7ff35ca |
| 84 | 2026-11-20 | `7ff35ca` | 3 | feat: upgrade Concept Web Knowledge Graph with drag physics, Path-Finder, edge relations, and fullscreen cockpit |
| 83 | 2026-11-20 | `c7096ab` | 1 | docs: sync PROJECT_LOG for commit 76d187c |
| 82 | 2026-11-20 | `76d187c` | 9 | feat: add Daily Constitutional Workout, Precedent Duel Arena, and Interactive Concept Web Graph |
| 81 | 2026-11-20 | `bda5d1d` | 1 | docs: sync PROJECT_LOG for commit d003041 |
| 80 | 2026-11-20 | `d003041` | 9 | feat: add Pocket Cheatsheet Modal, Trap-Buster Reflex Game, and Universal Command Palette deep indexing |
| 79 | 2026-11-20 | `094e7fd` | 1 | docs: refresh project log snapshot |
| 78 | 2026-11-20 | `99a2930` | 5 | feat(speed-hacks): add bidirectional article solver, constitutional majority matrix simulator, and knowledge graph navigation |
| 77 | 2026-11-20 | `593b6ff` | 1 | docs: refresh project log snapshot |
| 76 | 2026-11-20 | `363d360` | 3 | fix(speed-hacks): convert +89/+90 tiles into responsive inline expandable accordions |
| 75 | 2026-11-20 | `e952afe` | 4 | feat: embed contextual speed hacks in Bare Act Explorer and add 7 Master Cheat Codes Wall |
| 74 | 2026-11-20 | `b3963a3` | 6 | feat: add Fast-Track Constitutional Mastery Vault with Magic +89/+90 Rule & Mnemonic Engines |
| 73 | 2026-11-20 | `9c25d8b` | 6 | feat: add Constitutional Readiness Index (CRI) and 25-Part Syllabus Heatmap |
| 72 | 2026-11-19 | `12c64b5` | 2 | feat(mains-mock): add 12 multi-tier drills and custom exam paper generator |
| 71 | 2026-11-19 | `5bbabe8` | 13 | feat: add Answer Evaluator, Precedent Clash Arena, Judgment Writing Lab, and 3-Hour Mains Mock Hall |
| 70 | 2026-11-19 | `96d143e` | 4 | feat(mains): complete 100-Question Master Question Bank with Batch 3 & 4 integration across all marks tiers |
| 69 | 2026-11-19 | `46802c4` | 4 | feat(mains): expand Master Question Bank to 44 questions across 5M-20M marks tiers |
| 68 | 2026-11-19 | `a025b61` | 6 | feat(mains): add Mains PYQ bank with marks/word limits, interactive hover intel callouts, and handwritten page pacer |
| 67 | 2026-11-19 | `78c5f7d` | 3 | fix(theme): replace harsh yellow/amber with dynamic theme tokens in Real Case Stories and Bare Act Explorer |
| 66 | 2026-11-19 | `75be064` | 4 | feat(cases): expand real case law stories to 65 landmark precedents across Parts I to XXI |
| 65 | 2026-11-19 | `a15f579` | 5 | feat(cases): add 100% authentic real case law stories across Bare Act articles |
| 64 | 2026-11-19 | `7aac50b` | 15 | feat(arcade): build Constitutional Arcade with Chief Justice Bench Sim, 60s Article Blitz, Writs Emergency Room, and Judicial Career Progression |
| 63 | 2026-11-18 | `3ce9f3d` | 15 | feat: complete all 106 Amendments, ELI5 modes, Progress Vault backup, and code-split lazy loading |
| 62 | 2026-11-18 | `9e33658` | 16 | feat(flashcards): expand 5-Box Leitner SRS app-wide across all datasets, views, and all 15 Bootcamp Days |
| 61 | 2026-11-18 | `7da595c` | 4 | chore(logging): add persistent PROJECT_LOG.md, automated log:update script, and AGENTS.md logging rule |
| 60 | 2026-11-17 | `c4ae501` | 6 | feat(eli5): add plain-english breakdowns, analogies, and practical scenario toggles across Bare Act, Doctrines, and Parts views |
| 59 | 2026-11-17 | `be6170e` | 3 | feat(landing): declutter landing page to focus on Preamble and core learning gateways; make theme color swatch and save buttons compact icon-only |
| 58 | 2026-11-17 | `be52fbc` | 5 | feat(ux): reorder landing page into 4-stage learning roadmap (study material -> case law -> practice -> 15-day bootcamp) and integrate typography options into unified Theme & Typography header menu |
| 57 | 2026-11-17 | `ef6f11d` | 9 | fix(ui): audit and resolve desktop nav clipping, add Tailwind v4 @theme tokens, define core keyframe microanimations, and apply tactile micro-interactions across views |
| 56 | 2026-11-17 | `5b5bd8a` | 2 | feat: upgrade to 5-Box Leitner Spaced Repetition SRS flashcard engine with mistakes sync and keyboard controls |
| 55 | 2026-11-17 | `30a2cc8` | 2 | feat: embed dedicated Synaptic Memory Tile Matcher inside all 15 Bootcamp Days as Task 6 and Sub-Tab 6 |
| 54 | 2026-11-16 | `fc1ea4c` | 10 | feat: expand Constitutional Synaptic Tile Matcher app-wide across all parts, schedules, doctrines, amendments, bootcamp and precedents |
| 53 | 2026-11-16 | `a5532b7` | 5 | feat: implement Constitutional Synaptic Tile Matcher gamified memory blitz arena |
| 52 | 2026-11-16 | `3db5394` | 6 | feat: complete Clause-by-Clause Bare Act Explorer (Articles 1-395) with amendment diffs and footnotes |
| 51 | 2026-11-16 | `ea3d899` | 14 | feat: add Spaced Flashcards, Precedent Lineage Trees, Audio Lab & Viva, 2023 PYQs, and PWA packaging |
| 50 | 2026-11-16 | `a058cc1` | 10 | feat: add Timed Mock Simulator, Mistakes Notebook, Mains Writing Lab, Printable Revision Sheets, and Vite chunking |
| 49 | 2026-11-15 | `b351247` | 7 | feat(dictionary): add universal double-click word inspector and global modal with practical illustrative examples |
| 48 | 2026-11-15 | `51cc213` | 4 | fix(theme): harmonize Chalk theme palette with royal indigo tokens and fix low-contrast text |
| 47 | 2026-11-15 | `5eba82b` | 8 | feat(bootcamp): complete Day 15 full syllabus mock with 200 MCQs and 10 Master Comprehension Case Studies |
| 46 | 2026-11-15 | `1022b50` | 8 | feat(bootcamp): complete Day 14 with 200 MCQs and 10 Master Comprehension Case Studies |
| 45 | 2026-11-15 | `ece9ca8` | 8 | feat(bootcamp): complete Day 13 with 200 MCQs across 5 rounds and 10 comprehension case studies |
| 44 | 2026-11-15 | `4c05d96` | 8 | feat(bootcamp): complete Day 12 with 200 MCQs across 5 rounds and 10 comprehension case studies |
| 43 | 2026-11-15 | `f88f557` | 8 | feat(bootcamp): complete Day 11 with 200 MCQs across 5 rounds and 10 comprehension case studies |
| 42 | 2026-11-15 | `2096e89` | 8 | feat(bootcamp): complete Day 10 with 200 MCQs across 5 rounds and 10 comprehension case studies |
| 41 | 2026-11-15 | `4f121c2` | 8 | feat(bootcamp): complete Day 9 with 200 MCQs across 5 rounds and 10 comprehension case studies |
| 40 | 2026-11-15 | `ff408a1` | 8 | feat(bootcamp): add 200 MCQs across 5 rounds and 10 comprehension case studies for Day 8 |
| 39 | 2026-11-15 | `6b562e3` | 8 | feat(bootcamp): add 200 MCQs across 5 rounds and 10 comprehension case studies for Day 7 |
| 38 | 2026-11-15 | `406b8e0` | 8 | feat(bootcamp): add 200 MCQs across 5 rounds and 10 comprehension case studies for Day 6 |
| 37 | 2026-11-15 | `3256fe4` | 8 | feat(bootcamp): add 200 MCQs across 5 rounds and 10 comprehension case studies for Day 5 |
| 36 | 2026-11-15 | `02e0b69` | 8 | feat(bootcamp): add 200 MCQs in 5 rounds and 10 comprehension case studies for Day 4 |
| 35 | 2026-11-15 | `54059a6` | 8 | feat(bootcamp): add 200 MCQs in 5 rounds and 10 comprehension case studies for Day 3 |
| 34 | 2026-11-15 | `f4b0190` | 9 | feat(bootcamp): add 200 MCQs in 5 rounds and 10 comprehension case studies for Day 2 |
| 33 | 2026-11-15 | `6de8c28` | 11 | feat(bootcamp): add 200 MCQs in 5 rounds and 10 comprehension case studies for Day 1 with interactive drill UI and mistake notebook |
| 32 | 2026-11-15 | `196ed49` | 2 | feat: add framed model answers, word limits, and scoring rubrics to all-India master questions |
| 31 | 2026-11-15 | `ee3b990` | 2 | feat: add All-India Law and Judicial exam topic frequency matrix and master question blueprints |
| 30 | 2026-11-14 | `e401e54` | 4 | feat: complete all 24 past 10-year JKPSC Mains questions with 50-mark model answers and rubrics |
| 29 | 2026-11-14 | `0d9fb08` | 5 | feat: add dedicated JKPSC Prosecuting Officer Mains 10-Year PYQ Vault with model answers and scoring rubrics |
| 28 | 2026-11-14 | `7a96362` | 2 | feat: display real-world practical scenario and bare act text in bootcamp article dossier |
| 27 | 2026-11-14 | `58746c9` | 4 | feat: add comprehensive day study section, module deep-links, interactive article dossier reader, and all-in-one view mode |
| 26 | 2026-11-14 | `86520c9` | 9 | feat: complete 15-day JKPSC PO bootcamp with 300 MCQs, heatmap, and case problems |
| 25 | 2026-11-14 | `e980352` | 2 | feat: add classic landmark counterparts and visual evolution lineage tracks |
| 24 | 2026-11-14 | `a859fb4` | 3 | feat: integrate 2024-2025 landmark SC Constitution Bench cases across Landmark Hub and Article Cards |
| 23 | 2026-11-14 | `dcda4f9` | 1 | feat: add In re Article 370 (2023) 5-Judge Constitution Bench to Landmark Cases Hub |
| 22 | 2026-11-14 | `f3c4d68` | 1 | feat: expand legal dictionary to 215 monumental terms covering BNS, BNSS, BSA, and Constitutional Law |
| 21 | 2026-11-14 | `3fcf3c8` | 1 | chore: ignore scratch directory |
| 20 | 2026-11-14 | `0240adc` | 3 | feat: enhance Ink (pure black/cyan), Paper (rubric crimson), Chalk (royal indigo), and add Mono Pink theme |
| 19 | 2026-11-14 | `eb17fbd` | 2 | feat: wire dictionary into global search modal and active recall quiz |
| 18 | 2026-11-14 | `409818a` | 5 | feat: expand legal dictionary to 133 exhaustive terms and wire annotations across all views |
| 17 | 2026-11-14 | `9ae7353` | 2 | feat: add Magna Carta, Bill of Rights, and wire hover annotations into Part header descriptions |
| 16 | 2026-11-14 | `6b3d205` | 6 | feat: expand legal dictionary to 73 terms and wire universal hover-engine into Overview, Articles, and Landmark views |
| 15 | 2026-11-14 | `650124e` | 9 | feat: add interactive Legal Dictionary and hover-engine with real-world examples |
| 14 | 2026-11-14 | `e3546e4` | 2 | feat: complete 100% syllabus alignment with Judiciary curriculum by adding Parliamentary and Supreme Court articles (Arts 79, 80, 81, 85, 100, 102, 108, 112, 114, 134, 137) |
| 13 | 2026-11-14 | `4fb3dbf` | 9 | feat: complete 100% substantive expansion across all 25 parts of the Constitution (Parts VIII, IX-A, IX-B, X, XIII, XIV-A, XVI, XIX, XXII) |
| 12 | 2026-11-14 | `e365e73` | 8 | feat: complete Phase 4 expansion of Parts I, II, IV-A, IX, XV, XVII with deep analytical coverage |
| 11 | 2026-11-13 | `eae5768` | 8 | feat: complete Phase 3 expansion of Parts XI, XII, XIV, XVIII, XX, XXI with deep constitutional analysis |
| 10 | 2026-11-13 | `fc3e951` | 8 | feat: complete Phase 2 expansion of Part V (The Union) and Part VI (The States) with Executive Clemency SVG |
| 9 | 2026-11-13 | `a423d55` | 9 | feat: complete Phase 1 expansion of Part III (Arts 12-35) & Part IV (Arts 36-51) with Criminal-Constitutional Pipeline SVG |
| 8 | 2026-11-13 | `bbe62d6` | 2 | fix(ui): responsive navigation drawer for split-screen and collapsible country selector |
| 7 | 2026-11-13 | `d93d4f5` | 4 | fix(layout): extract view mode switcher into dedicated toolbar, fix header text wrapping, and prevent left-side nav clipping |
| 6 | 2026-11-13 | `7ebb8b7` | 10 | feat(ui): add collapsible buttons and drawers for themes, typography, topic clusters, blueprints, and navigation |
| 5 | 2026-11-13 | `19a5ef8` | 18 | fix(ui): polish vector blueprints, eliminate text leakage, and enhance responsive layout |
| 4 | 2026-11-13 | `e491e23` | 7 | Expand to 100 Landmark Constitutional Precedents across 20 topics with 8 judicial lineages |
| 3 | 2026-11-13 | `fb8f99c` | 7 | Add 50 landmark case laws (5 per topic), Precedent Lineage SVG, and interactive case law lab |
| 2 | 2026-11-13 | `dc47388` | 13 | feat: complete all 25 parts, 1-395 articles index, 1-106 amendments, and 14 tactical SVGs |
| 1 | 2026-11-13 | `3c486dd` | 51 | feat: complete modern Indian Constitution mastery app with tactile editorial SVGs and themes |
<!-- AUTO:COMMITS:END -->
