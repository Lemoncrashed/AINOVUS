# AINOVUS — Development Execution Plan

> Document: `docs/09-development-execution-plan.md`  
> Status: **ACTIVE Execution Plan v1.0**（Readiness Patch applied）  
> Last Updated: **2026-08-29**  
> Upstream: `docs/00`–`08`（**08 FROZEN**）· `context/decisions.md` · Repository Evidence  
> Downstream: Cursor continuous implementation · Verification · MVP Ready evidence  

**本文档回答：** HOW / WHERE / WHICH tasks / dependencies / verification / when DONE / when STOP。  
**本文档不是：** 第二份 Development Plan；不重新定义产品；不修改冻结的 08；不实现业务代码（本文创建时）。

**硬约束：** 不修改 `docs/08-development-plan.md`。Phase 编号与 08 完全一致（Phase 0–12）。Priority `P0/P1/P2` ≠ Phase 编号。

---

## 0. Document Status & Governance

| Item | Value |
|------|-------|
| Role | Execution-level SoT for Cursor continuous delivery |
| Authority under | Frozen `docs/08-development-plan.md` + ACTIVE 00–07 + `context/decisions.md` |
| Implementation code at create time | **None** (plan only) |
| Backend / Admin | **NOT STARTED** (repo evidence) |
| Flutter | CURRENT UI Prototype `ainovus-app` **0.10.100** + DEMO data |

If 09 conflicts with 08: **08 wins**; record `BLOCKED / OWNER DECISION REQUIRED` in §34. Do not edit 08.

---

## 1. Purpose

Operationalize frozen 08 into executable, verifiable Cursor tasks so that a new session can:

1. Read this document  
2. Find the first **READY** task  
3. Implement → Verify → Record evidence  
4. Continue until STOP conditions  

Eliminate human prompt-per-task loops for ordinary engineering work.

---

## 2. Relationship to 00–08

| Doc | Role vs 09 |
|-----|------------|
| 00–05 | Product / BR / UF / UI semantics — **preserve**; do not redesign |
| 06 | Architecture boundaries — follow |
| 07 | API **TARGET contract** — implement against; do not invent endpoints |
| **08** | **WHAT / WHEN / Gates / MVP Ready** — **FROZEN**; 09 only executes |
| decisions.md | DEC-003…005 + future Owner decisions |

09 must **not** duplicate 08 narrative. 09 maps 08 Phases → `EXEC-P*-*` tasks.

---

## 3. Frozen SoT Rules

1. **Do not modify** `docs/08-development-plan.md`.  
2. Production / Integration **default Remote Repository**; Mock = dev/test/controlled fallback only.  
3. **No Production Mock Access Rule**; Access = **Server authoritative** (ARCH-001).  
4. For You = **Clip Feed** ≠ Player; Watch Full → **Detail** → Player (DEC-003).  
5. Commerce complete only if **DG-PAY PASSED** full sandbox loop; Intent Mock + Manual Grant ≠ Commerce Completed.  
6. Coins only if **DG-COINS Enabled** (Phase 7 DEPENDENT).  
7. **K8s Deferred** (DEC-004) — not MVP.  
8. Do not freeze Backend Framework / DB / Cloud / CDN / Payment / Auth / Push Providers unless Owner decides.  
9. Admin publish lifecycle: inherit 00–07; else **TEMP** minimal states only (not CONFIRMED).  
10. Preserve working Flutter prototype — incremental Repository migration, no full rewrite.

---

## 4. Repository Evidence Baseline

Audited 2026-08-29.

### 4.1 Flutter (`ainovus-app/`)

| Evidence | Path / Fact |
|----------|-------------|
| Package | `ainovus_app` **0.10.100+10100**; SDK `^3.10.1` |
| Entry | `lib/main.dart` → Splash → `MainShell` |
| Shell / IA | `lib/screens/shell.dart` — Home / For You / Member / My List / Profile (`IndexedStack`) |
| Screens | `home_screen.dart`, `for_you_screen.dart`, `member_screen.dart`, `my_list_screen.dart`, `profile_screen.dart`, `search_screen.dart`, `detail_screen.dart`, `player_screen.dart`, `login_screen.dart`, `paywall_sheet.dart`, `secondary_screens.dart`, … |
| State | `lib/core/state/prototype_scope.dart` — theme/locale/tab only; **no session** |
| Mock | `lib/data/mock_data.dart`, `lib/data/for_you_clip.dart` |
| Access DEMO | `lib/core/playback/episode_access.dart` (`EpisodeAccessResolver`) |
| Player | `video_player` + **local assets**; `episode_navigation.dart`, `for_you_pool.dart` |
| HTTP / Repository | **ABSENT** (no dio/http client) |
| Tests | `test/widget_test.dart`, `test/episode_access_test.dart`, `test/for_you_clip_test.dart` |
| Orphan | `lib/screens/discover_screen.dart` — **unreferenced**; do not restore Discover IA |

### 4.2 Backend / Admin / Infra

| Area | Path | Status |
|------|------|--------|
| API | `ainovus-api/` | **NOT STARTED** (empty except `.DS_Store`) |
| Admin | `ainovus-admin/` | **NOT STARTED** (empty) |
| Docker / CI / scripts / `.env*` / DB migrations | — | **ABSENT** |
| Package mgr (app) | `ainovus-app/pubspec.yaml` | PRESENT |
| Package mgr (api/admin) | — | ABSENT |

---

## 5. Current Implementation Status

| Area | Status |
|------|--------|
| Five-tab UI | CURRENT UI |
| Catalog / Search / Detail data | CURRENT DEMO (`MockData`) |
| For You | CURRENT UI + DEMO clips |
| Player UX | CURRENT UI + DEMO media/access |
| Auth | DEMO UI only |
| Progress / My List | DEMO filters on MockData |
| Membership / Paywall | DEMO UI |
| Wallet / Coins | DEMO / **DEPENDENT** |
| Backend API | **NOT STARTED** |
| Admin CMS | **NOT STARTED** |
| Observability / Push / Analytics | **NOT STARTED** |
| Testing | PARTIAL (3 test files) |

---

## 6. Execution Model

```text
START → Read 09 + relevant SoT → Inspect repo
  → Select first READY task → Execute → Verify → Record evidence
  → Update Execution Ledger (§33) → Recalculate READY
  → Continue until STOP
```

**Task types:** IMPLEMENTATION | VERIFICATION | DECISION/BLOCKER  

**Migration path (mandatory for Mock→Remote):**  
Existing Screen → Interface → Mock Repo → Remote Repo → Integration → Verify → Mock removed from Production authority.

**Single-executor assumption:** plan works for one Cursor session / one developer; parallel marks are optional only.

---

## 7. Task State Machine

```text
BACKLOG → READY → IN_PROGRESS → IMPLEMENTED → VERIFYING → VERIFIED → DONE
                              ↘ BLOCKED
```

| State | Meaning |
|-------|---------|
| BACKLOG | Dependencies or gates not met |
| READY | Preconditions + deps DONE; not gate-blocked |
| IN_PROGRESS | Actively implementing |
| IMPLEMENTED | Code written; not yet verified |
| VERIFYING | Running checks |
| VERIFIED | Checks passed |
| DONE | Verified + evidence recorded in ledger |
| BLOCKED | Owner Decision / external gate / SoT conflict |

**DONE requires verification.** Writing code alone ≠ DONE.

---

## 8. Decision / Blocker Model

### When Cursor MUST STOP (Owner Decision)

A–J per prompt 09 §10 (undefined product; SoT conflict; Decision Gate; frozen SoT change; invent BR; change API contract; Auth/Pay/Coins/Guest unresolved for production; unauthorized destructive migration; unsafe security inference; violate 08).

**Stop report template:**

```text
BLOCKER ID:
TASK ID:
PROBLEM:
EVIDENCE:
IMPACT:
OPTIONS:
RECOMMENDED OPTION:
REQUIRED OWNER DECISION:
```

### When Cursor must NOT stop

Naming, helpers, test layout, HTTP client internals, adapting to existing code, package API changes, fixing own test failures, minimal refactors required by current task.


### TEMP Engineering Decision（自动执行规则）

**【只有真正 BLOCKING 的 Product / Architecture / Provider Decision Gate 才要求 Cursor 停止并等待 Owner。】**

#### A. 允许自主 TEMP（记录后继续；不写成 CONFIRMED）

在不违反 00–08 ACTIVE SoT 的前提下，Cursor **可以且应当**自行选择并继续：

- Backend Framework 的 **TEMP** 选择  
- 本地 / 开发用 DB 的 **TEMP** 选择（≠ 正式生产 DB Decision）  
- Flutter HTTP Client  
- Repository 内部实现  
- Test Framework / Logging implementation  
- 普通工程依赖、本地开发环境工具、非业务性技术实现细节  

执行要求：

1. 选择合理 TEMP implementation  
2. 明确标记 `Decision Status = TEMP`  
3. 记录选择理由（Ledger / Task Evidence）  
4. 继续后续 READY Task  
5. **不得**把 TEMP 写成 `CONFIRMED`  
6. **不得**据此改变 Architecture Decision / 正式 Provider 决策 / SoT  

**不得**仅因上述 TEMP 工程细节尚未 Owner 确认而将任务标为 BLOCKED，或要求新的人类 Prompt。

#### B. 仍必须 STOP / BLOCK（等待 Owner）

- DG-AUTH 正式登录方式  
- DG-GUEST  
- DG-PAY 正式支付 Provider  
- DG-COINS  
- DG-MEDIA 正式 CDN / Transcode / Streaming Provider  
- DG-PUSH 正式 Push Provider  
- 正式 Cloud Provider  
- **正式生产 DB Decision**（若 00–08 尚未确认；TEMP 开发库 ≠ 生产 DB Decision）  
- 任何会改变 00–08 ACTIVE SoT 的业务或架构决策  
- DG-VERSION / SoT Conflict 的最终裁决  
- 安全边界或 API Contract 无法可靠确定  

**TEMP ≠ CONFIRMED ≠ Production Provider Decision ≠ 修改 SoT。**

普通 Engineering Implementation Decision → TEMP → 记录 → 继续。  
正式 Product / Architecture / Provider Decision Gate → STOP → BLOCKED → Owner Decision。


### Decision authority (project hierarchy)

1. Explicit current EXEC task  
2. Frozen 08  
3. 07 API Spec  
4. 06 Architecture  
5. 00–05 product/BR/UF/UI  
6. `context/decisions.md`  
7. Existing repository  
8. Normal engineering judgment  

Conflict → STOP; do not silent-pick.

---

## 9. Execution Rules for Cursor

1. Never edit `docs/08-development-plan.md`.  
2. Prefer reuse; minimal change; preserve five-tab IA and Player/For You semantics.  
3. Do not invent providers or mark DEMO as Production complete.  
4. After each DONE: update §33 Ledger + `context/handover.md` + `tasks/current-task.md` lightly.  
5. On ordinary failure: inspect → repair → re-verify (do not ask Owner).  
6. On gate-blocked production claim: use TEMP / preparatory / BLOCKED as defined in task.  
7. Production configs: `useRemote=true` default; no Mock Access authority.  
8. Resume: re-read ledger; if partial task found, repair before starting new READY task.

---
## 10. Phase 0 Execution Tasks

> Baseline & Readiness only — not a second analysis project.
### EXEC-P0-001 — Confirm SoT availability

| Field | Content |
|-------|---------|
| **Phase** | Phase 0 |
| **Workstream** | WS-01 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | READY |
| **Objective** | Verify docs/00–08 and decisions.md readable; record versions/status headers. |
| **Why** | 08 Phase 0 readiness |
| **Preconditions** | Repo present |
| **Dependencies** | — |
| **SoT** | docs/00–08; context/decisions.md; AGENTS.md |
| **Repository Evidence** | `docs/`, `context/decisions.md` |
| **Scope** | Read-only confirmation checklist in ledger notes |
| **Non-Scope** | Do not rewrite SoT |
| **Implementation Steps** | 1) Open each docs/0x header Status 2) Confirm 08 FROZEN note in 09 3) Note open Gates list from 08 §23 |
| **Existing files** | docs/* (read) |
| **New files** | — |
| **Untouched** | All SoT bodies (no edits) |
| **Verification** | Checklist complete in evidence note |
| **Acceptance** | All ACTIVE docs present; 08 marked frozen for execution |
| **Evidence Required** | Markdown note with file list + Gate IDs OPEN |
| **Exit Criteria** | Gates listed; no SoT edits |
| **Failure / Blocker** | If a doc missing → BLOCKED |
### EXEC-P0-002 — Confirm Flutter prototype runs

| Field | Content |
|-------|---------|
| **Phase** | Phase 0 |
| **Workstream** | WS-01 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | READY |
| **Objective** | Run or document how to run ainovus-app; confirm five tabs reachable. |
| **Why** | Preserve prototype (DP-04) |
| **Preconditions** | Flutter SDK available |
| **Dependencies** | EXEC-P0-001  |
| **SoT** | 08 §5; README |
| **Repository Evidence** | ainovus-app/pubspec.yaml; lib/screens/shell.dart |
| **Scope** | Document run command + smoke observation |
| **Non-Scope** | No feature changes |
| **Implementation Steps** | 1) `cd ainovus-app && flutter pub get` 2) `flutter analyze` (note issues) 3) Record run command from README |
| **Existing files** | README.md (read) |
| **New files** | — |
| **Untouched** | lib/** |
| **Verification** | analyze exit recorded; five-tab paths confirmed from code |
| **Acceptance** | Prototype confirmed runnable or blockers listed |
| **Evidence Required** | Command output excerpt |
| **Exit Criteria** | No code change required for DONE |
| **Failure / Blocker** | If Flutter missing → BLOCKED env |
### EXEC-P0-003 — Confirm API/Admin empty state

| Field | Content |
|-------|---------|
| **Phase** | Phase 0 |
| **Workstream** | WS-01 |
| **Type** | VERIFICATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | READY |
| **Objective** | Reconfirm ainovus-api and ainovus-admin NOT STARTED. |
| **Why** | Evidence-first; avoid false DONE |
| **Preconditions** | — |
| **Dependencies** | EXEC-P0-001 |
| **SoT** | 08 §0; 07 §0 |
| **Repository Evidence** | ainovus-api/; ainovus-admin/ |
| **Scope** | List directory contents in evidence |
| **Non-Scope** | Do not scaffold yet (Phase 1) |
| **Implementation Steps** | 1) ls both dirs 2) Confirm no package manifests |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Empty/not-started confirmed |
| **Acceptance** | Matches 08 NOT STARTED |
| **Evidence Required** | ls output |
| **Exit Criteria** | Empty/not-started confirmed in evidence |
| **Failure / Blocker** | If unexpected code found → STOP Owner (status conflict) |
### EXEC-P0-004 — Publish Gate snapshot for execution

| Field | Content |
|-------|---------|
| **Phase** | Phase 0 |
| **Workstream** | WS-01 |
| **Type** | DECISION/BLOCKER |
| **Seriality** | SERIAL |
| **Status** | READY |
| **Objective** | Create execution-facing Gate register copy in 09 ledger (status OPEN unless Owner updated decisions). |
| **Why** | 08 DG-* must gate dependent work |
| **Preconditions** | EXEC-P0-001 |
| **Dependencies** | EXEC-P0-001  |
| **SoT** | 08 §23; decisions.md |
| **Repository Evidence** | 08 Decision Gate Register |
| **Scope** | Fill §34 initial OPEN gates |
| **Non-Scope** | Do not close gates |
| **Implementation Steps** | 1) Copy Gate IDs 2) Mark OPEN/UNKNOWN from decisions 3) Link blocking EXEC tasks |
| **Existing files** | — |
| **New files** | — (use §34) |
| **Untouched** | 08 |
| **Verification** | §34 populated |
| **Acceptance** | All DG-* listed |
| **Evidence Required** | §34 table |
| **Exit Criteria** | No silent PASSED |
| **Failure / Blocker** | If Owner already passed a gate in decisions → reflect evidence |
### EXEC-P0-005 — Execution environment conventions

| Field | Content |
|-------|---------|
| **Phase** | Phase 0 |
| **Workstream** | WS-01 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Document local env conventions: Flutter path, future API base URL placeholder, feature flag naming `useRemote`. |
| **Why** | Phase 1 needs conventions without locking providers |
| **Preconditions** | EXEC-P0-002 |
| **Dependencies** | EXEC-P0-002  |
| **SoT** | 08 Phase 1; 07 path prefix |
| **Repository Evidence** | No .env.example today |
| **Scope** | Add `docs` note inside 09 §4 or `ainovus-app` README section only if needed; prefer 09 appendix note |
| **Non-Scope** | Do not choose cloud/DB |
| **Implementation Steps** | 1) Define placeholder `API_BASE_URL` TBD 2) Define `useRemote` default false in debug / true in production profile intent 3) Record in 09 evidence |
| **Existing files** | ainovus-app/README if exists |
| **New files** | PATH TO CONFIRM: optional `.env.example` later in P1 |
| **Untouched** | Production secrets |
| **Verification** | Conventions written |
| **Acceptance** | Cursor can start P1 without guessing flag names |
| **Evidence Required** | Text in ledger |
| **Exit Criteria** | P0 complete → unlock P1 READY |
| **Failure / Blocker** | — |

## 11. Phase 1 Execution Tasks

> Shared Foundation: Client Repository skeleton + Backend scaffold. Framework/DB production **TBD**; Cursor may pick **TEMP** stack per §8 (not CONFIRMED).
### EXEC-P1-001 — TEMP Backend stack selection (framework / dev DB)

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Select **TEMP** Backend Framework + TEMP local/dev persistence approach; record as TEMP; unlock scaffold. Do **not** freeze production stack as CONFIRMED. |
| **Why** | 08 Non-Goals forbid CONFIRMED vendor lock; TEMP Engineering Decision allows continue without Owner Prompt for ordinary stack choice |
| **Preconditions** | Phase 0 DONE |
| **Dependencies** | EXEC-P0-005  |
| **SoT** | 08 Phase 1; DG-DB (production decision separate); 06; §8 TEMP rules |
| **Repository Evidence** | ainovus-api empty |
| **Scope** | Choose TEMP stack; write TEMP rationale in Ledger; proceed to EXEC-P1-002 |
| **Non-Scope** | Do not invent CONFIRMED production DB/Cloud; do not close DG-DB as PASSED for production |
| **Implementation Steps** | 1) Pick TEMP framework + TEMP local/dev DB (or file/sqlite TEMP) 2) Mark `Decision Status = TEMP` + rationale 3) Do not write CONFIRMED 4) Continue EXEC-P1-002 |
| **Existing files** | context/decisions.md (optional note only if Owner later confirms) |
| **New files** | — |
| **Untouched** | 08 |
| **Verification** | TEMP choice recorded; scaffold unblocked |
| **Acceptance** | TEMP stack selected and documented; production DG-DB remains OPEN |
| **Evidence Required** | Ledger note: TEMP framework + TEMP storage + rationale |
| **Exit Criteria** | TEMP recorded → EXEC-P1-002 READY |
| **Failure / Blocker** | Only STOP if choice would violate 00–08 or claim CONFIRMED production provider/DB |
### EXEC-P1-002 — Scaffold ainovus-api project (TEMP stack)

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Initialize API project under ainovus-api with health route capability planned. |
| **Why** | 08 Phase 1 Backend |
| **Preconditions** | EXEC-P1-001 resolved TEMP/PASSED |
| **Dependencies** | EXEC-P1-001  |
| **SoT** | 07 §4–5; 08 §6 |
| **Repository Evidence** | ainovus-api/ |
| **Scope** | Create project skeleton + README |
| **Non-Scope** | No business endpoints yet; no provider lock beyond TEMP |
| **Implementation Steps** | 1) Init project 2) README run instructions 3) Config placeholder for DB URL TBD |
| **Existing files** | — |
| **New files** | ainovus-api/** (new) |
| **Untouched** | Flutter app |
| **Verification** | Project builds/runs locally |
| **Acceptance** | `/` or health route compilable next task |
| **Evidence Required** | tree + run output |
| **Exit Criteria** | Scaffold exists |
| **Failure / Blocker** | Stack conflict → STOP |
### EXEC-P1-003 — Implement GET /health + /api/v1 prefix + envelope

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Health endpoint; all API under `/api/v1`; unified success/error envelope + requestId per 07. |
| **Why** | 08 Phase 1 Acceptance; 07 conventions |
| **Preconditions** | EXEC-P1-002 |
| **Dependencies** | EXEC-P1-002  |
| **SoT** | 07 §4–5; path-prefix rule in 08 |
| **Repository Evidence** | 07 envelope sections |
| **Scope** | Implement middleware/helpers |
| **Non-Scope** | No Catalog yet |
| **Implementation Steps** | 1) Mount `/api/v1` 2) `GET /health` or `/api/v1/health` as 07 allows — prefer documented health 3) requestId on responses 4) error shape |
| **Existing files** | ainovus-api/* |
| **New files** | middleware/envelope modules PATH TO CONFIRM |
| **Untouched** | Client |
| **Verification** | curl health 200 + requestId; error sample |
| **Acceptance** | Envelope matches 07 |
| **Evidence Required** | curl transcripts |
| **Exit Criteria** | Contract smoke pass |
| **Failure / Blocker** | Ambiguous health path → follow 07; if conflict STOP |
### EXEC-P1-004 — Client: add HTTP dependency + ApiClient shell

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | BACKLOG |
| **Objective** | Add HTTP client dependency; create thin ApiClient with base URL + requestId header hook. |
| **Why** | Repository foundation |
| **Preconditions** | P0 done |
| **Dependencies** | EXEC-P0-005  |
| **SoT** | 07; 08 Phase 1 Client |
| **Repository Evidence** | pubspec.yaml lacks http/dio |
| **Scope** | Add dep + ApiClient |
| **Non-Scope** | No UI rewrite; do not pick analytics SDKs |
| **Implementation Steps** | 1) Choose http or dio via engineering judgment (not SoT lock) 2) ApiClient 3) parse envelope helper |
| **Existing files** | ainovus-app/pubspec.yaml |
| **New files** | lib/core/network/* PATH TO CONFIRM |
| **Untouched** | screens/** business logic |
| **Verification** | Unit test envelope parse |
| **Acceptance** | Client can call health when API up |
| **Evidence Required** | test output |
| **Exit Criteria** | ApiClient exists |
| **Failure / Blocker** | — |
### EXEC-P1-005 — Define CatalogRepository interface + models mapping plan

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Introduce repository interfaces for home/dramas/search without wiring all screens yet. |
| **Why** | Migration path Interface first |
| **Preconditions** | EXEC-P1-004 |
| **Dependencies** | EXEC-P1-004  |
| **SoT** | 08 DP-05; 07 Catalog |
| **Repository Evidence** | MockData in lib/data/mock_data.dart |
| **Scope** | Interfaces + DTO mappers stubs |
| **Non-Scope** | Do not remove MockData yet |
| **Implementation Steps** | 1) Define interfaces 2) Map DramaItem fields carefully 3) Keep screens compiling |
| **Existing files** | lib/data/mock_data.dart (read) |
| **New files** | lib/data/repositories/* PATH TO CONFIRM |
| **Untouched** | Player access logic |
| **Verification** | Analyzer clean |
| **Acceptance** | Interfaces compile |
| **Evidence Required** | analyze |
| **Exit Criteria** | Ready for Mock impl |
| **Failure / Blocker** | — |
### EXEC-P1-006 — Implement MockCatalogRepository

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Wrap existing MockData behind CatalogRepository. |
| **Why** | Keep prototype working during migration |
| **Preconditions** | EXEC-P1-005 |
| **Dependencies** | EXEC-P1-005  |
| **SoT** | 08 DP-04/05 |
| **Repository Evidence** | mock_data.dart |
| **Scope** | Mock repo impl |
| **Non-Scope** | No remote yet |
| **Implementation Steps** | 1) Implement 2) Optional DI/factory 3) Default still mock |
| **Existing files** | — |
| **New files** | lib/data/repositories/mock_* |
| **Untouched** | DiscoverScreen orphan policy unchanged |
| **Verification** | Unit tests vs MockData |
| **Acceptance** | Home data via mock repo possible |
| **Evidence Required** | test |
| **Exit Criteria** | Mock repo DONE |
| **Failure / Blocker** | — |
### EXEC-P1-007 — Feature flag useRemote + wiring point

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Introduce `useRemote` (debug default false; document production default true). |
| **Why** | 08 Mock/Remote rule |
| **Preconditions** | EXEC-P1-006 |
| **Dependencies** | EXEC-P1-006  |
| **SoT** | 08 Phase 1; Production Remote rule |
| **Repository Evidence** | prototype_scope.dart |
| **Scope** | Flag + repository selector |
| **Non-Scope** | Do not enable remote in prod without API |
| **Implementation Steps** | 1) Flag source (env/compile) 2) Selector returns Mock|Remote 3) Document |
| **Existing files** | lib/core/state/prototype_scope.dart |
| **New files** | lib/core/config/* |
| **Untouched** | UI semantics |
| **Verification** | Flag toggles repo in debug |
| **Acceptance** | Selector works |
| **Evidence Required** | test or manual note |
| **Exit Criteria** | Foundation client complete enough for P2 |
| **Failure / Blocker** | — |
### EXEC-P1-008 — Verify Flutter↔API health integration (optional early)

| Field | Content |
|-------|---------|
| **Phase** | Phase 1 |
| **Workstream** | WS-02 |
| **Type** | VERIFICATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | BACKLOG |
| **Objective** | If API up: call health from debug screen or test; else document deferred to P2. |
| **Why** | Prove pipe |
| **Preconditions** | EXEC-P1-003 + EXEC-P1-004 |
| **Dependencies** | EXEC-P1-003; EXEC-P1-004  |
| **SoT** | 08 Phase 1 |
| **Repository Evidence** | — |
| **Scope** | Integration smoke |
| **Non-Scope** | No catalog |
| **Implementation Steps** | 1) Point base URL to local API 2) GET health 3) Record |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | 200 + envelope |
| **Acceptance** | Health reachable from client or explicitly deferred with reason |
| **Evidence Required** | curl/log |
| **Exit Criteria** | P1 exit |
| **Failure / Blocker** | API down → defer not FAIL if documented |

## 12. Phase 2 Execution Tasks

> Catalog Vertical Slice — Home / Detail / Search remote read.
### EXEC-P2-001 — Seed minimal Catalog data (API)

| Field | Content |
|-------|---------|
| **Phase** | Phase 2 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Provide seed dramas/episodes/categories sufficient for Home/Search/Detail (SQL/seed/TEMP admin-less). |
| **Why** | 08 Phase 2 Backend |
| **Preconditions** | EXEC-P1-003 |
| **Dependencies** | EXEC-P1-003  |
| **SoT** | 07 §8–11,§19; 08 §7 |
| **Repository Evidence** | Empty API |
| **Scope** | Seed mechanism TEMP |
| **Non-Scope** | Not full CMS (Phase 8) |
| **Implementation Steps** | 1) Persist minimal rows 2) IDs stable for client tests |
| **Existing files** | — |
| **New files** | seed files PATH TO CONFIRM |
| **Untouched** | Payment |
| **Verification** | Seed list documented |
| **Acceptance** | ≥1 drama with episodes |
| **Evidence Required** | seed dump |
| **Exit Criteria** | Ready for endpoints |
| **Failure / Blocker** | DG-DB unresolved → TEMP store only |
### EXEC-P2-002 — Implement Catalog read APIs

| Field | Content |
|-------|---------|
| **Phase** | Phase 2 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement GET /home, /dramas, /dramas/{id}, /dramas/{id}/episodes, /search, /categories under /api/v1. |
| **Why** | 08 Phase 2; 07 Catalog |
| **Preconditions** | EXEC-P2-001 |
| **Dependencies** | EXEC-P2-001  |
| **SoT** | 07 Catalog/Search/Home |
| **Repository Evidence** | 07 endpoint catalog |
| **Scope** | Handlers + tests |
| **Non-Scope** | No Access/Commerce |
| **Implementation Steps** | 1) Routes 2) Envelope 3) Contract tests |
| **Existing files** | — |
| **New files** | route modules PATH TO CONFIRM |
| **Untouched** | Auth optional for public read per 07 |
| **Verification** | curl each endpoint |
| **Acceptance** | Matches 07 fields needed for UI |
| **Evidence Required** | curl + tests |
| **Exit Criteria** | API catalog read DONE |
| **Failure / Blocker** | Field conflict with UI → map adapter; SoT conflict STOP |
### EXEC-P2-003 — RemoteCatalogRepository

| Field | Content |
|-------|---------|
| **Phase** | Phase 2 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement remote repo calling Catalog APIs. |
| **Why** | Client remote path |
| **Preconditions** | EXEC-P1-007 + EXEC-P2-002 |
| **Dependencies** | EXEC-P1-007; EXEC-P2-002  |
| **SoT** | 08 Phase 2 Client |
| **Repository Evidence** | ApiClient; interfaces |
| **Scope** | Remote impl + error mapping |
| **Non-Scope** | Do not delete Mock |
| **Implementation Steps** | 1) HTTP calls 2) Map DTO→UI models 3) Error states |
| **Existing files** | — |
| **New files** | remote_catalog_repository.dart PATH TO CONFIRM |
| **Untouched** | Player |
| **Verification** | Unit/mockito or fake server tests |
| **Acceptance** | Remote returns data when flag on |
| **Evidence Required** | tests |
| **Exit Criteria** | Remote repo ready |
| **Failure / Blocker** | — |
### EXEC-P2-004 — Wire HomeScreen to CatalogRepository

| Field | Content |
|-------|---------|
| **Phase** | Phase 2 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Home uses repository; preserve UI. |
| **Why** | Incremental migration |
| **Preconditions** | EXEC-P2-003 |
| **Dependencies** | EXEC-P2-003  |
| **SoT** | 05 UI; 04 UF-02; 08 |
| **Repository Evidence** | lib/screens/home_screen.dart |
| **Scope** | Replace MockData direct reads |
| **Non-Scope** | No IA change |
| **Implementation Steps** | 1) Inject repo 2) loading/error/empty 3) Continue Watching still from progress field when available |
| **Existing files** | home_screen.dart |
| **New files** | — |
| **Untouched** | shell.dart tab order |
| **Verification** | Widget/manual smoke |
| **Acceptance** | Home works mock+remote |
| **Evidence Required** | screenshot or test |
| **Exit Criteria** | Home migrated |
| **Failure / Blocker** | — |
### EXEC-P2-005 — Wire SearchScreen + DetailScreen

| Field | Content |
|-------|---------|
| **Phase** | Phase 2 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Search and Detail via repository. |
| **Why** | Critical paths A/B |
| **Preconditions** | EXEC-P2-004 |
| **Dependencies** | EXEC-P2-004  |
| **SoT** | UF-03–05; 07 |
| **Repository Evidence** | search_screen.dart; detail_screen.dart |
| **Scope** | Wire repos; episode list from API when remote |
| **Non-Scope** | No Player access change yet |
| **Implementation Steps** | 1) Search 2) Detail + episodes 3) Navigate Player still local access DEMO until P4 |
| **Existing files** | search_screen.dart; detail_screen.dart |
| **New files** | — |
| **Untouched** | for_you_screen semantics |
| **Verification** | Smoke A/B |
| **Acceptance** | Search→Detail works remote |
| **Evidence Required** | evidence |
| **Exit Criteria** | Catalog client slice DONE |
| **Failure / Blocker** | — |
### EXEC-P2-006 — Catalog integration verification (Remote default intent)

| Field | Content |
|-------|---------|
| **Phase** | Phase 2 |
| **Workstream** | WS-04 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | With useRemote=true against local API: Splash→Home→Search→Detail; five tabs OK. |
| **Why** | 08 Phase 2 Acceptance |
| **Preconditions** | EXEC-P2-005 |
| **Dependencies** | EXEC-P2-005  |
| **SoT** | 08 §7 Acceptance; Path A/B |
| **Repository Evidence** | — |
| **Scope** | Run verification; record |
| **Non-Scope** | Do not claim Production deploy |
| **Implementation Steps** | 1) Flag on 2) Paths A/B 3) Confirm Mock not required |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Paths A/B pass |
| **Acceptance** | Phase 2 Acceptance met |
| **Evidence Required** | notes + optional screenshots |
| **Exit Criteria** | Unlock P4 catalog dep; P9 feed may start |
| **Failure / Blocker** | Fail → fix before DONE |

## 13. Phase 3 Execution Tasks

> Auth & Session — **DG-AUTH / DG-GUEST** gated.
### EXEC-P3-001 — DG-AUTH / DG-GUEST Owner Decision

| Field | Content |
|-------|---------|
| **Phase** | Phase 3 |
| **Workstream** | WS-05 |
| **Type** | DECISION/BLOCKER |
| **Seriality** | BLOCKED-BY-GATE |
| **Status** | BLOCKED |
| **Objective** | Resolve login method and guest policy OR authorize TEMP provider documented. |
| **Why** | 08 Phase 3 GATE |
| **Preconditions** | P1 foundation |
| **Dependencies** | EXEC-P1-007  |
| **SoT** | 08 DG-AUTH/GUEST; 07 §6; BR-AUTH |
| **Repository Evidence** | login_screen.dart DEMO only |
| **Scope** | Update decisions.md |
| **Non-Scope** | Do not invent production IdP |
| **Implementation Steps** | 1) STOP with options (email/OTP/OAuth/TEMP) 2) Wait Owner 3) Record |
| **Existing files** | context/decisions.md |
| **New files** | — |
| **Untouched** | 08 body |
| **Verification** | Decision recorded |
| **Acceptance** | TEMP or PASSED documented |
| **Evidence Required** | DEC id |
| **Exit Criteria** | Unblocks Auth impl |
| **Failure / Blocker** | Until then Auth production tasks BLOCKED |
### EXEC-P3-002 — Audit Login UI & session gaps

| Field | Content |
|-------|---------|
| **Phase** | Phase 3 |
| **Workstream** | WS-05 |
| **Type** | VERIFICATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | READY |
| **Objective** | Document current LoginScreen behavior and required session fields. |
| **Why** | Prep without waiting forever |
| **Preconditions** | — |
| **Dependencies** | EXEC-P0-002  |
| **SoT** | 04 UF-22/28; 05 |
| **Repository Evidence** | lib/screens/login_screen.dart |
| **Scope** | Read-only audit note in ledger |
| **Non-Scope** | No product change |
| **Implementation Steps** | 1) Read login_screen 2) List UI fields 3) Gap vs 07 Auth |
| **Existing files** | login_screen.dart |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Audit note |
| **Acceptance** | Gaps listed |
| **Evidence Required** | note |
| **Exit Criteria** | READY for interface |
| **Failure / Blocker** | — |
### EXEC-P3-003 — AuthRepository interface + secure storage selection

| Field | Content |
|-------|---------|
| **Phase** | Phase 3 |
| **Workstream** | WS-05 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Define AuthRepository; choose secure storage package (engineering). |
| **Why** | Session foundation |
| **Preconditions** | EXEC-P3-001 path clear |
| **Dependencies** | EXEC-P3-001; EXEC-P3-002  |
| **SoT** | 07 Auth; 08 Phase 3 |
| **Repository Evidence** | No session today |
| **Scope** | Interfaces + storage wrapper |
| **Non-Scope** | No Coins |
| **Implementation Steps** | 1) Interface login/logout/refresh/me 2) Secure storage 3) Token model |
| **Existing files** | pubspec.yaml |
| **New files** | lib/data/repositories/auth_*; lib/core/session/* |
| **Untouched** | Mock Access |
| **Verification** | Analyzer clean; storage roundtrip test |
| **Acceptance** | Interfaces + storage work |
| **Evidence Required** | tests |
| **Exit Criteria** | Ready for API |
| **Failure / Blocker** | If EXEC-P3-001 BLOCKED → this stays BACKLOG |
### EXEC-P3-004 — Backend Auth endpoints (TEMP or real)

| Field | Content |
|-------|---------|
| **Phase** | Phase 3 |
| **Workstream** | WS-05 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement POST /auth/login|/logout|/refresh and GET /me per 07 under TEMP provider if needed. |
| **Why** | Server session |
| **Preconditions** | EXEC-P1-003 + EXEC-P3-001 |
| **Dependencies** | EXEC-P1-003; EXEC-P3-001  |
| **SoT** | 07 §6–7 |
| **Repository Evidence** | — |
| **Scope** | Auth routes + password/TEMP issuer |
| **Non-Scope** | Do not claim final IdP |
| **Implementation Steps** | 1) Endpoints 2) Token issue 3) Auth middleware |
| **Existing files** | — |
| **New files** | auth modules PATH TO CONFIRM |
| **Untouched** | Commerce |
| **Verification** | Contract tests |
| **Acceptance** | Login returns token; /me works |
| **Evidence Required** | tests/curl |
| **Exit Criteria** | Auth API READY |
| **Failure / Blocker** | — |
### EXEC-P3-005 — Wire LoginScreen + session restore + logout

| Field | Content |
|-------|---------|
| **Phase** | Phase 3 |
| **Workstream** | WS-05 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Replace DEMO pop-only login with AuthRepository; Profile logout; restore on launch. |
| **Why** | Path H |
| **Preconditions** | EXEC-P3-003 + EXEC-P3-004 |
| **Dependencies** | EXEC-P3-003; EXEC-P3-004  |
| **SoT** | UF-22/28; 08 |
| **Repository Evidence** | login_screen.dart; profile_screen.dart |
| **Scope** | Wire UI; keep layout |
| **Non-Scope** | No paywall logic |
| **Implementation Steps** | 1) Login submit 2) Persist 3) Restore 4) Logout clears |
| **Existing files** | login_screen.dart; profile_screen.dart; main.dart |
| **New files** | — |
| **Untouched** | For You pipeline |
| **Verification** | Path H smoke |
| **Acceptance** | Login→Me→Logout works |
| **Evidence Required** | evidence |
| **Exit Criteria** | Phase 3 core DONE |
| **Failure / Blocker** | — |
### EXEC-P3-006 — Auth tests + attach bearer to ApiClient

| Field | Content |
|-------|---------|
| **Phase** | Phase 3 |
| **Workstream** | WS-05 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Unit/integration tests; ApiClient sends Authorization when session present. |
| **Why** | Hardening |
| **Preconditions** | EXEC-P3-005 |
| **Dependencies** | EXEC-P3-005  |
| **SoT** | 07; 08 testing |
| **Repository Evidence** | ApiClient |
| **Scope** | Interceptor + tests |
| **Non-Scope** | — |
| **Implementation Steps** | 1) Tests 2) 401 handling hook |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Tests pass; authorized calls work |
| **Acceptance** | Auth verified |
| **Evidence Required** | test log |
| **Exit Criteria** | P3 exit |
| **Failure / Blocker** | — |

## 14. Phase 4 Execution Tasks

> Access / Entitlement / Playback — Server authoritative. Isolate Mock Access from Production.
### EXEC-P4-001 — Backend Access decision API

| Field | Content |
|-------|---------|
| **Phase** | Phase 4 |
| **Workstream** | WS-06 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement access endpoint per 07 returning server AccessDecision. |
| **Why** | ARCH-001; 08 Phase 4 |
| **Preconditions** | EXEC-P2-002 + EXEC-P3-004 |
| **Dependencies** | EXEC-P2-002; EXEC-P3-004  |
| **SoT** | 07 §12; ARCH-001 |
| **Repository Evidence** | EpisodeAccessResolver client mock |
| **Scope** | Server rules engine minimal TEMP |
| **Non-Scope** | No payment grant yet (stub entitlements OK) |
| **Implementation Steps** | 1) Endpoint 2) Decision payload 3) Tests for free/locked |
| **Existing files** | — |
| **New files** | access service PATH TO CONFIRM |
| **Untouched** | Coins |
| **Verification** | Contract tests |
| **Acceptance** | Server decides play/lock |
| **Evidence Required** | tests |
| **Exit Criteria** | Access API READY |
| **Failure / Blocker** | — |
### EXEC-P4-002 — Backend Playback Session API

| Field | Content |
|-------|---------|
| **Phase** | Phase 4 |
| **Workstream** | WS-06 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Return stream URL / session for entitled playback (local/static URL OK; CDN TBD). |
| **Why** | 08 Playback; DG-MEDIA soft |
| **Preconditions** | EXEC-P4-001 |
| **Dependencies** | EXEC-P4-001  |
| **SoT** | 07 Playback; DG-MEDIA |
| **Repository Evidence** | Local mp4 assets in app |
| **Scope** | Session endpoint |
| **Non-Scope** | Do not lock CDN vendor |
| **Implementation Steps** | 1) Session create 2) URL field 3) Expiry TBD minimal |
| **Existing files** | — |
| **New files** | playback session module |
| **Untouched** | Admin |
| **Verification** | curl session |
| **Acceptance** | URL returned when allowed |
| **Evidence Required** | curl |
| **Exit Criteria** | Session API READY |
| **Failure / Blocker** | CDN choice → do not block MVP URL |
### EXEC-P4-003 — Client AccessRepository; quarantine Mock resolver

| Field | Content |
|-------|---------|
| **Phase** | Phase 4 |
| **Workstream** | WS-06 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Remote access repo; EpisodeAccessResolver only behind non-prod flag; never Production authority. |
| **Why** | 08 Mock Access ban |
| **Preconditions** | EXEC-P4-001 + EXEC-P1-007 |
| **Dependencies** | EXEC-P4-001; EXEC-P1-007  |
| **SoT** | 08; episode_access.dart |
| **Repository Evidence** | lib/core/playback/episode_access.dart |
| **Scope** | Repo + gate mock |
| **Non-Scope** | Do not change For You≠Player |
| **Implementation Steps** | 1) Interface 2) Remote 3) Isolate mock 4) Update tests |
| **Existing files** | episode_access.dart; episode_access_test.dart |
| **New files** | access_repository* |
| **Untouched** | for_you_screen nav rules |
| **Verification** | Tests prove remote path; mock not used when useRemote |
| **Acceptance** | Production path uses server |
| **Evidence Required** | tests |
| **Exit Criteria** | Access client READY |
| **Failure / Blocker** | — |
### EXEC-P4-004 — Wire PlayerScreen to Access + Session; re-fetch on episode change

| Field | Content |
|-------|---------|
| **Phase** | Phase 4 |
| **Workstream** | WS-06 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Each episode / AutoNext / sheet selection re-fetches Access; play via session URL when remote. |
| **Why** | 08 Phase 4 Client; Path C |
| **Preconditions** | EXEC-P4-002 + EXEC-P4-003 |
| **Dependencies** | EXEC-P4-002; EXEC-P4-003  |
| **SoT** | BR-PLAYER; UF-08–15; 05 |
| **Repository Evidence** | player_screen.dart; episode_navigation.dart |
| **Scope** | Wire fetch; keep UX controls always visible per 05 |
| **Non-Scope** | Do not merge For You into Player |
| **Implementation Steps** | 1) On open episode fetch access 2) Session URL to video_player network 3) Locked→paywall entry unchanged DEMO until P6 |
| **Existing files** | player_screen.dart; player_sheets.dart; episode_sheet.dart |
| **New files** | — |
| **Untouched** | for_you_screen.dart pipeline |
| **Verification** | Path C smoke |
| **Acceptance** | Swipe episodes re-check access |
| **Evidence Required** | evidence |
| **Exit Criteria** | Playback vertical slice core DONE |
| **Failure / Blocker** | Network media fail → fallback strategy without inventing CDN |
### EXEC-P4-005 — Media POC note (DG-MEDIA)

| Field | Content |
|-------|---------|
| **Phase** | Phase 4 |
| **Workstream** | WS-06 |
| **Type** | VERIFICATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | BACKLOG |
| **Objective** | Document TEMP stream strategy; optional HLS later; no K8s. |
| **Why** | DG-MEDIA |
| **Preconditions** | EXEC-P4-002 |
| **Dependencies** | EXEC-P4-002  |
| **SoT** | DG-MEDIA; DEC-004 |
| **Repository Evidence** | — |
| **Scope** | Short evidence note |
| **Non-Scope** | No provider lock |
| **Implementation Steps** | 1) Record current URL strategy 2) Open questions for Owner |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Note filed in §34 if decision needed |
| **Acceptance** | POC documented |
| **Evidence Required** | note |
| **Exit Criteria** | Non-blocking |
| **Failure / Blocker** | — |
### EXEC-P4-006 — Phase 4 verification

| Field | Content |
|-------|---------|
| **Phase** | Phase 4 |
| **Workstream** | WS-06 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Catalog→Detail→Access→Play integration; no Mock Access with useRemote. |
| **Why** | 08 Phase 4 Acceptance |
| **Preconditions** | EXEC-P4-004 |
| **Dependencies** | EXEC-P4-004  |
| **SoT** | 08; Path C |
| **Repository Evidence** | — |
| **Scope** | E2E notes |
| **Non-Scope** | — |
| **Implementation Steps** | 1) Remote on 2) Play entitled 3) Locked shows lock not false play |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Pass criteria |
| **Acceptance** | Access server authoritative demonstrated |
| **Evidence Required** | evidence |
| **Exit Criteria** | P4 DONE |
| **Failure / Blocker** | — |

## 15. Phase 5 Execution Tasks

> Progress / Continue Watching / My List — Server authority.
### EXEC-P5-001 — Backend Progress APIs

| Field | Content |
|-------|---------|
| **Phase** | Phase 5 |
| **Workstream** | WS-08 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement GET/PUT progress per 07; server is authority. |
| **Why** | 08 Phase 5; API-06 |
| **Preconditions** | EXEC-P3-004 + EXEC-P4-001 |
| **Dependencies** | EXEC-P3-004; EXEC-P4-001  |
| **SoT** | 07 §13 |
| **Repository Evidence** | Mock progress fields only |
| **Scope** | Progress handlers + idempotent/last-write policy as 07 |
| **Non-Scope** | No analytics events required |
| **Implementation Steps** | 1) Routes 2) Auth required 3) Tests |
| **Existing files** | — |
| **New files** | progress module PATH TO CONFIRM |
| **Untouched** | Coins |
| **Verification** | Contract tests |
| **Acceptance** | Progress persists across requests |
| **Evidence Required** | tests |
| **Exit Criteria** | Progress API READY |
| **Failure / Blocker** | — |
### EXEC-P5-002 — Backend My List APIs

| Field | Content |
|-------|---------|
| **Phase** | Phase 5 |
| **Workstream** | WS-09 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement /me/following|history|reminders per 07. |
| **Why** | 08 Phase 5 |
| **Preconditions** | EXEC-P5-001 |
| **Dependencies** | EXEC-P5-001  |
| **SoT** | 07 §15 |
| **Repository Evidence** | my_list_screen DEMO slices |
| **Scope** | List CRUD endpoints |
| **Non-Scope** | Push for reminders = later DG-PUSH |
| **Implementation Steps** | 1) Following 2) History 3) Reminders storage without push send |
| **Existing files** | — |
| **New files** | mylist module PATH TO CONFIRM |
| **Untouched** | For You algorithm |
| **Verification** | Contract tests |
| **Acceptance** | Lists mutate server-side |
| **Evidence Required** | tests |
| **Exit Criteria** | My List API READY |
| **Failure / Blocker** | — |
### EXEC-P5-003 — Client ProgressRepository + Player reporting

| Field | Content |
|-------|---------|
| **Phase** | Phase 5 |
| **Workstream** | WS-08 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Report progress from Player; Home Continue Watching from server when remote. |
| **Why** | Path D |
| **Preconditions** | EXEC-P5-001 + EXEC-P4-004 |
| **Dependencies** | EXEC-P5-001; EXEC-P4-004  |
| **SoT** | 08; UF Continue |
| **Repository Evidence** | player_screen.dart; home_screen.dart |
| **Scope** | Wire progress put/get |
| **Non-Scope** | No UI redesign |
| **Implementation Steps** | 1) Repo 2) Periodic/on-pause put 3) Home continue source |
| **Existing files** | player_screen.dart; home_screen.dart |
| **New files** | progress_repository* |
| **Untouched** | shell IA |
| **Verification** | Path D smoke |
| **Acceptance** | Continue Watching reflects server |
| **Evidence Required** | evidence |
| **Exit Criteria** | Progress client DONE |
| **Failure / Blocker** | — |
### EXEC-P5-004 — Wire MyListScreen to remote lists

| Field | Content |
|-------|---------|
| **Phase** | Phase 5 |
| **Workstream** | WS-09 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Following/History/Reminders via repositories. |
| **Why** | Path E |
| **Preconditions** | EXEC-P5-002 |
| **Dependencies** | EXEC-P5-002; EXEC-P5-003  |
| **SoT** | BR-MYLIST; 08 |
| **Repository Evidence** | my_list_screen.dart |
| **Scope** | Replace MockData.take filters |
| **Non-Scope** | Do not invent reminder push UX beyond SoT |
| **Implementation Steps** | 1) Load tabs 2) Follow/unfollow 3) Empty states |
| **Existing files** | my_list_screen.dart; secondary_screens HistoryScreen |
| **New files** | — |
| **Untouched** | DiscoverScreen |
| **Verification** | Path E smoke |
| **Acceptance** | Lists sync |
| **Evidence Required** | evidence |
| **Exit Criteria** | Phase 5 DONE core |
| **Failure / Blocker** | — |
### EXEC-P5-005 — Phase 5 verification

| Field | Content |
|-------|---------|
| **Phase** | Phase 5 |
| **Workstream** | WS-08 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Verify progress + lists with useRemote; regression five tabs. |
| **Why** | 08 Acceptance |
| **Preconditions** | EXEC-P5-004 |
| **Dependencies** | EXEC-P5-004  |
| **SoT** | 08 Phase 5 |
| **Repository Evidence** | — |
| **Scope** | Verification record |
| **Non-Scope** | — |
| **Implementation Steps** | 1) Multi-step progress 2) Follow 3) History |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Pass |
| **Acceptance** | Server authority shown |
| **Evidence Required** | evidence |
| **Exit Criteria** | P5 exit |
| **Failure / Blocker** | — |

## 16. Phase 6 Execution Tasks

> Membership & Commerce — **DG-PAY**. Fallback ≠ Commerce Completed.
### EXEC-P6-001 — DG-PAY Owner Decision

| Field | Content |
|-------|---------|
| **Phase** | Phase 6 |
| **Workstream** | WS-10 |
| **Type** | DECISION/BLOCKER |
| **Seriality** | BLOCKED-BY-GATE |
| **Status** | BLOCKED |
| **Objective** | Resolve payment provider OR authorize sandbox adapter path; Scope Exception process if excluding Commerce from MVP. |
| **Why** | 08 DG-PAY Resolution Rule |
| **Preconditions** | P3 done |
| **Dependencies** | EXEC-P3-006  |
| **SoT** | 08 §23 DG-PAY Rule; ARCH-003 |
| **Repository Evidence** | paywall_sheet DEMO; MockData.paymentMethods |
| **Scope** | decisions.md update |
| **Non-Scope** | Do not invent production PSP as CONFIRMED |
| **Implementation Steps** | 1) STOP with options 2) Owner PASSED sandbox provider OR Exception 3) Record |
| **Existing files** | context/decisions.md |
| **New files** | — |
| **Untouched** | 08 |
| **Verification** | Decision recorded |
| **Acceptance** | Unblocks real commerce OR documents Exception |
| **Evidence Required** | DEC/Exception id |
| **Exit Criteria** | Clarify Commerce MVP path |
| **Failure / Blocker** | Until PASSED, full Path G BLOCKED |
### EXEC-P6-002 — Backend Membership plans + status

| Field | Content |
|-------|---------|
| **Phase** | Phase 6 |
| **Workstream** | WS-10 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement plans/status APIs per 07. |
| **Why** | 08 Phase 6 |
| **Preconditions** | EXEC-P3-004 |
| **Dependencies** | EXEC-P3-004  |
| **SoT** | 07 §16 |
| **Repository Evidence** | member_screen DEMO |
| **Scope** | Membership endpoints |
| **Non-Scope** | No Coins SKUs unless DG-COINS |
| **Implementation Steps** | 1) Plans 2) Status for user 3) Tests |
| **Existing files** | — |
| **New files** | membership module |
| **Untouched** | Wallet |
| **Verification** | Contract tests |
| **Acceptance** | Status readable |
| **Evidence Required** | tests |
| **Exit Criteria** | Membership API READY |
| **Failure / Blocker** | — |
### EXEC-P6-003 — Commerce Intent + Grant + Webhook boundary

| Field | Content |
|-------|---------|
| **Phase** | Phase 6 |
| **Workstream** | WS-10 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement intents, idempotency, grant entitlement, webhook/confirm boundary; adapter interface without locking PSP until DG-PAY PASSED. |
| **Why** | 08 Commerce complete loop |
| **Preconditions** | EXEC-P6-001 path + EXEC-P6-002 + EXEC-P4-001 |
| **Dependencies** | EXEC-P6-001; EXEC-P6-002; EXEC-P4-001  |
| **SoT** | 07 §17; 08 DG-PAY Rule |
| **Repository Evidence** | — |
| **Scope** | Intent/grant services + adapter port |
| **Non-Scope** | Do not treat Manual Grant as complete Commerce |
| **Implementation Steps** | 1) POST intents 2) Idempotency keys 3) Adapter interface 4) If PASSED: sandbox adapter; if NOT: mock intent+manual grant labeled FALLBACK only 5) Grant updates entitlements 6) Client must re-fetch access |
| **Existing files** | — |
| **New files** | commerce/* PATH TO CONFIRM |
| **Untouched** | Coins ledger |
| **Verification** | Idempotency tests; grant tests |
| **Acceptance** | Loop works per gate state |
| **Evidence Required** | tests |
| **Exit Criteria** | Commerce backend READY-or-FALLBACK labeled |
| **Failure / Blocker** | Never mark fallback as Commerce Completed in ledger |
### EXEC-P6-004 — Wire Paywall + Payment screens; re-fetch Access on success

| Field | Content |
|-------|---------|
| **Phase** | Phase 6 |
| **Workstream** | WS-10 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Replace DEMO success-as-authority; after success call Access refresh then Player. |
| **Why** | Path G; ARCH-003 |
| **Preconditions** | EXEC-P6-003 + EXEC-P4-003 |
| **Dependencies** | EXEC-P6-003; EXEC-P4-003  |
| **SoT** | 08; paywall_sheet.dart |
| **Repository Evidence** | paywall_sheet.dart; secondary_screens Payment* |
| **Scope** | Wire intent; handle success/fail/cancel |
| **Non-Scope** | No fake entitlement from success page alone |
| **Implementation Steps** | 1) Create intent 2) Provider/sandbox UX 3) On success refresh access 4) Failed/cancelled no grant |
| **Existing files** | paywall_sheet.dart; secondary_screens.dart; member_screen.dart |
| **New files** | — |
| **Untouched** | For You |
| **Verification** | Path G if DG-PAY PASSED |
| **Acceptance** | Access refresh mandatory |
| **Evidence Required** | evidence |
| **Exit Criteria** | Client commerce wired |
| **Failure / Blocker** | If only fallback — mark VERIFIED-FALLBACK not Commerce MVP |
### EXEC-P6-005 — Commerce verification vs DG-PAY state

| Field | Content |
|-------|---------|
| **Phase** | Phase 6 |
| **Workstream** | WS-10 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | If PASSED: full sandbox Path G + idempotency. If NOT: verify fallback only + Exception present before any MVP Ready claim. |
| **Why** | 08 §22 Commerce criterion |
| **Preconditions** | EXEC-P6-004 |
| **Dependencies** | EXEC-P6-004  |
| **SoT** | 08 MVP Ready; DG-PAY Rule |
| **Repository Evidence** | — |
| **Scope** | Verification matrix |
| **Non-Scope** | Do not claim Commerce Completed on fallback |
| **Implementation Steps** | 1) Check gate status 2) Run appropriate suite 3) Update ledger labels |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Suite matches gate |
| **Acceptance** | Labels correct in ledger |
| **Evidence Required** | evidence |
| **Exit Criteria** | Phase 6 exit per gate |
| **Failure / Blocker** | Mismatch → FAIL not silent |

## 17. Phase 7 Execution Tasks

> Wallet / Coins — **DEPENDENT on DG-COINS**. No production Coins if OPEN.
### EXEC-P7-001 — DG-COINS Decision (block production wallet)

| Field | Content |
|-------|---------|
| **Phase** | Phase 7 |
| **Workstream** | WS-14 |
| **Type** | DECISION/BLOCKER |
| **Seriality** | BLOCKED-BY-GATE |
| **Status** | BLOCKED |
| **Objective** | Confirm Enabled/Disabled. If OPEN/Disabled: skip Wallet APIs; hide Coins SKU (`showCoinsOption`). |
| **Why** | ARCH-004; 08 Phase 7 |
| **Preconditions** | — |
| **Dependencies** | EXEC-P6-005  |
| **SoT** | 08 DG-COINS; prototype_scope.showCoinsOption |
| **Repository Evidence** | prototype_scope.dart showCoinsOption; DEMO sheets |
| **Scope** | Decision + UI hide if disabled |
| **Non-Scope** | Do not implement ledger if not Enabled |
| **Implementation Steps** | 1) Owner decision 2) If Disabled/OPEN: ensure Coins UI hidden for production flag 3) If Enabled: unlock EXEC-P7-002 |
| **Existing files** | prototype_scope.dart; profile/member coins entry points |
| **New files** | — |
| **Untouched** | 08 |
| **Verification** | Decision recorded; UI policy applied |
| **Acceptance** | No accidental Coins launch |
| **Evidence Required** | DEC id |
| **Exit Criteria** | Either SKIP or continue |
| **Failure / Blocker** | Default: BLOCKED production wallet |
### EXEC-P7-002 — Wallet APIs + client (ONLY if DG-COINS Enabled)

| Field | Content |
|-------|---------|
| **Phase** | Phase 7 |
| **Workstream** | WS-14 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Implement wallet/top-up/spend/ledger per 07; client wiring. |
| **Why** | 08 Phase 7 If Enabled |
| **Preconditions** | EXEC-P7-001 Enabled |
| **Dependencies** | EXEC-P7-001  |
| **SoT** | 07 §18 |
| **Repository Evidence** | DEMO wallet sheets in secondary_screens |
| **Scope** | Full wallet slice |
| **Non-Scope** | Do not run if not Enabled |
| **Implementation Steps** | 1) APIs 2) Idempotency 3) Client 4) Tests |
| **Existing files** | secondary_screens.dart |
| **New files** | wallet modules |
| **Untouched** | Catalog |
| **Verification** | Tests + smoke |
| **Acceptance** | Wallet works |
| **Evidence Required** | tests |
| **Exit Criteria** | P7 DONE or N/A |
| **Failure / Blocker** | If not Enabled → mark task CANCELLED/N/A |

## 18. Phase 8 Execution Tasks

> Admin / CMS Foundation — after Catalog model stable. Lifecycle TEMP≠CONFIRMED.
### EXEC-P8-001 — Scaffold ainovus-admin (React/Next CLIENT/PLANNED)

| Field | Content |
|-------|---------|
| **Phase** | Phase 8 |
| **Workstream** | WS-11 |
| **Type** | IMPLEMENTATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | BACKLOG |
| **Objective** | Initialize admin app; no version lock as CONFIRMED. |
| **Why** | 08 Phase 8 |
| **Preconditions** | EXEC-P1-002 + EXEC-P2-002 |
| **Dependencies** | EXEC-P1-002; EXEC-P2-002  |
| **SoT** | 08 Phase 8; 06 Admin |
| **Repository Evidence** | ainovus-admin empty |
| **Scope** | Scaffold + README |
| **Non-Scope** | No financial CMS; no invented review workflow |
| **Implementation Steps** | 1) Init 2) README 3) Env placeholder for Admin API URL |
| **Existing files** | — |
| **New files** | ainovus-admin/** |
| **Untouched** | Flutter IA |
| **Verification** | App runs empty shell |
| **Acceptance** | Admin boots |
| **Evidence Required** | run output |
| **Exit Criteria** | Ready for auth |
| **Failure / Blocker** | Stack TEMP labeled |
### EXEC-P8-002 — Admin auth + App/Admin credential separation

| Field | Content |
|-------|---------|
| **Phase** | Phase 8 |
| **Workstream** | WS-11 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Simple admin login; separate credentials from app users. |
| **Why** | 08 Acceptance credential boundary |
| **Preconditions** | EXEC-P8-001 + EXEC-P3-004 patterns |
| **Dependencies** | EXEC-P8-001  |
| **SoT** | 07 §21; 08 Phase 8 |
| **Repository Evidence** | — |
| **Scope** | Admin auth |
| **Non-Scope** | No full RBAC product invention beyond简版 |
| **Implementation Steps** | 1) Admin user TEMP 2) Login 3) Guard routes |
| **Existing files** | — |
| **New files** | admin auth modules |
| **Untouched** | App Auth providers claim |
| **Verification** | Login works |
| **Acceptance** | Separated credentials evidenced |
| **Evidence Required** | note |
| **Exit Criteria** | Auth ready |
| **Failure / Blocker** | — |
### EXEC-P8-003 — Drama/Episode CRUD + TEMP publish state

| Field | Content |
|-------|---------|
| **Phase** | Phase 8 |
| **Workstream** | WS-11 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Minimal CRUD; publish state from upstream or TEMP minimal (e.g. draft/published TEMP) — not CONFIRMED state machine. |
| **Why** | 08 Admin lifecycle rule |
| **Preconditions** | EXEC-P8-002 + EXEC-P2-001 model |
| **Dependencies** | EXEC-P8-002; EXEC-P2-001  |
| **SoT** | 08 Phase 8 Publish Lifecycle; 07 Admin boundary |
| **Repository Evidence** | — |
| **Scope** | CRUD UI + Admin APIs |
| **Non-Scope** | Do not invent Review/Approved/Archived as CONFIRMED |
| **Implementation Steps** | 1) Drama CRUD 2) Episode CRUD 3) TEMP status field documented 4) Optional Clip |
| **Existing files** | — |
| **New files** | admin pages + admin API routes |
| **Untouched** | Payment admin |
| **Verification** | Create→publish→visible to catalog API |
| **Acceptance** | Path I possible |
| **Evidence Required** | evidence |
| **Exit Criteria** | CMS minimal DONE |
| **Failure / Blocker** | State invention pressure → STOP Owner |
### EXEC-P8-004 — Verify Admin publish → App Catalog sees drama

| Field | Content |
|-------|---------|
| **Phase** | Phase 8 |
| **Workstream** | WS-11 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Path I end-to-end. |
| **Why** | 08 Phase 8 Acceptance |
| **Preconditions** | EXEC-P8-003 + EXEC-P2-006 |
| **Dependencies** | EXEC-P8-003; EXEC-P2-006  |
| **SoT** | 08 Path I |
| **Repository Evidence** | — |
| **Scope** | E2E verification |
| **Non-Scope** | — |
| **Implementation Steps** | 1) Publish in admin 2) App remote home/detail shows |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Visible in app |
| **Acceptance** | Path I pass |
| **Evidence Required** | evidence |
| **Exit Criteria** | P8 exit |
| **Failure / Blocker** | — |

## 19. Phase 9 Execution Tasks

> For You Remote Clip Feed — Feed depends Phase 2; Watch Full联调 depends Phase 4.
### EXEC-P9-001 — Backend GET /for-you/feed (non-algorithmic OK)

| Field | Content |
|-------|---------|
| **Phase** | Phase 9 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Clip feed API; curated/manual/popular TEMP supply; not recommendation algorithm. |
| **Why** | 08 Phase 9; Feed after Catalog stable |
| **Preconditions** | EXEC-P2-002 |
| **Dependencies** | EXEC-P2-002  |
| **SoT** | 07 §10; 08 Phase 9 Depends(Feed) |
| **Repository Evidence** | ForYouCatalog local |
| **Scope** | Feed endpoint returning clips with drama refs |
| **Non-Scope** | Do not build Phase 12 algorithm |
| **Implementation Steps** | 1) Feed schema 2) Seed clips 3) Tests |
| **Existing files** | — |
| **New files** | for-you module |
| **Untouched** | Player episode APIs misuse |
| **Verification** | Contract tests |
| **Acceptance** | Feed returns clips not episodes |
| **Evidence Required** | tests |
| **Exit Criteria** | Feed API READY |
| **Failure / Blocker** | — |
### EXEC-P9-002 — ForYouRepository + wire ForYouScreen

| Field | Content |
|-------|---------|
| **Phase** | Phase 9 |
| **Workstream** | WS-04 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Remote feed; preserve Clip→Clip; Watch Full→Detail. |
| **Why** | DEC-003; 08 Phase 9 |
| **Preconditions** | EXEC-P9-001 + EXEC-P1-007 |
| **Dependencies** | EXEC-P9-001; EXEC-P1-007  |
| **SoT** | 04 UF-06/07; 05; for_you_screen.dart |
| **Repository Evidence** | for_you_screen.dart; for_you_clip.dart; for_you_pool.dart |
| **Scope** | Repo + wire; keep pool UX |
| **Non-Scope** | Never Clip→Episode Player |
| **Implementation Steps** | 1) Remote repo 2) Wire screen 3) Keep Watch Full→Detail 4) Update for_you_clip_test |
| **Existing files** | for_you_screen.dart; for_you_clip.dart |
| **New files** | for_you_repository* |
| **Untouched** | player_screen episode pipeline |
| **Verification** | Feed remote; nav invariant tests |
| **Acceptance** | Clip feed semantics preserved |
| **Evidence Required** | tests + smoke |
| **Exit Criteria** | Feed client DONE |
| **Failure / Blocker** | — |
### EXEC-P9-003 — Watch Full → Detail → Player integration verify

| Field | Content |
|-------|---------|
| **Phase** | Phase 9 |
| **Workstream** | WS-06 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | After Phase 4 ready: verify Path F fully. |
| **Why** | 08 Phase 9 Depends(联调) |
| **Preconditions** | EXEC-P9-002 + EXEC-P4-006 |
| **Dependencies** | EXEC-P9-002; EXEC-P4-006  |
| **SoT** | 08 Path F |
| **Repository Evidence** | — |
| **Scope** | Path F verification |
| **Non-Scope** | Do not shortcut to Player |
| **Implementation Steps** | 1) Watch Full 2) Land Detail 3) Play episode |
| **Existing files** | for_you_screen.dart; detail_screen.dart |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Path F pass |
| **Acceptance** | Clip≠Episode evidenced |
| **Evidence Required** | evidence |
| **Exit Criteria** | P9 DONE |
| **Failure / Blocker** | If P4 not ready: Feed may be DONE but联调 BACKLOG |

## 20. Phase 10 Execution Tasks

> Notification / Analytics / Observability — mostly P1/P2; non-blocking MVP except basic logs.
### EXEC-P10-001 — API request logging + requestId already enforced

| Field | Content |
|-------|---------|
| **Phase** | Phase 10 |
| **Workstream** | WS-13 |
| **Type** | IMPLEMENTATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | BACKLOG |
| **Objective** | Ensure structured logs with requestId on API; minimal observability foundation. |
| **Why** | 08 Phase 10 skeleton |
| **Preconditions** | EXEC-P1-003 |
| **Dependencies** | EXEC-P1-003  |
| **SoT** | 07 API-12; 08 Phase 10 |
| **Repository Evidence** | — |
| **Scope** | Logging middleware |
| **Non-Scope** | No full APM vendor lock |
| **Implementation Steps** | 1) Log requests 2) Correlate requestId |
| **Existing files** | ainovus-api middleware |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Logs show requestId |
| **Acceptance** | Basic observability |
| **Evidence Required** | log sample |
| **Exit Criteria** | MVP-nonblock DONE |
| **Failure / Blocker** | — |
### EXEC-P10-002 — DG-PUSH / devices API preparatory

| Field | Content |
|-------|---------|
| **Phase** | Phase 10 |
| **Workstream** | WS-13 |
| **Type** | DECISION/BLOCKER |
| **Seriality** | BLOCKED-BY-GATE |
| **Status** | BLOCKED |
| **Objective** | If DG-PUSH OPEN: define BLOCKED production push; optional POST /me/devices stub marked TEMP/non-prod. |
| **Why** | 08 P1 Push |
| **Preconditions** | P3 |
| **Dependencies** | EXEC-P3-006  |
| **SoT** | 07 §20; DG-PUSH |
| **Repository Evidence** | — |
| **Scope** | Stub or BLOCKED task only |
| **Non-Scope** | No provider SDK as CONFIRMED |
| **Implementation Steps** | 1) Check gate 2) Either BLOCKED report or TEMP stub undocumented as prod |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Gate status clear |
| **Acceptance** | No fake Push Complete |
| **Evidence Required** | note |
| **Exit Criteria** | Defer to Phase 12 container |
| **Failure / Blocker** | Default BLOCKED prod push |
### EXEC-P10-003 — Analytics events API optional stub

| Field | Content |
|-------|---------|
| **Phase** | Phase 10 |
| **Workstream** | WS-13 |
| **Type** | IMPLEMENTATION |
| **Seriality** | PARALLEL-SAFE |
| **Status** | BACKLOG |
| **Objective** | POST /events optional P2 — only stub if costless; else BACKLOG Future. |
| **Why** | 08 P2 Analytics |
| **Preconditions** | — |
| **Dependencies** | EXEC-P10-001  |
| **SoT** | 07 §23 |
| **Repository Evidence** | — |
| **Scope** | Optional |
| **Non-Scope** | Do not require for MVP Ready |
| **Implementation Steps** | 1) Decide skip vs stub 2) Record |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Documented skip or stub |
| **Acceptance** | Not MVP blocking |
| **Evidence Required** | note |
| **Exit Criteria** | OK |
| **Failure / Blocker** | — |

## 21. Phase 11 Execution Tasks

> MVP Integration & Hardening — Production default Remote; 08 §22 checklist evidence.
### EXEC-P11-001 — Production profile: useRemote default true; strip Mock Access authority

| Field | Content |
|-------|---------|
| **Phase** | Phase 11 |
| **Workstream** | WS-01 |
| **Type** | IMPLEMENTATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Ensure release/integration config defaults Remote; Mock Access impossible in prod builds. |
| **Why** | 08 Phase 11; Production rules |
| **Preconditions** | P2–P9 applicable DONE |
| **Dependencies** | EXEC-P2-006; EXEC-P4-006; EXEC-P5-005; EXEC-P9-002  |
| **SoT** | 08 §17/§22 |
| **Repository Evidence** | useRemote flag |
| **Scope** | Build flavors/config |
| **Non-Scope** | Do not delete Mock code used for tests |
| **Implementation Steps** | 1) Prod defaults 2) Assert guards 3) Tests for guards |
| **Existing files** | config modules |
| **New files** | — |
| **Untouched** | 08 |
| **Verification** | Prod cannot use Mock Access |
| **Acceptance** | Guards verified |
| **Evidence Required** | tests |
| **Exit Criteria** | Authority OK |
| **Failure / Blocker** | — |
### EXEC-P11-002 — Execute Critical Paths A–I (applicable)

| Field | Content |
|-------|---------|
| **Phase** | Phase 11 |
| **Workstream** | WS-01 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Run 08 Path A–I; skip/waive only with documented Exception (e.g. G if DG-PAY Exception). |
| **Why** | 08 §21 Paths; MVP Ready |
| **Preconditions** | EXEC-P11-001 + commerce state |
| **Dependencies** | EXEC-P11-001; EXEC-P6-005; EXEC-P8-004; EXEC-P9-003; EXEC-P3-006  |
| **SoT** | 08 Paths A–I |
| **Repository Evidence** | — |
| **Scope** | Checklist evidence pack |
| **Non-Scope** | Do not redefine flows |
| **Implementation Steps** | 1) Run each path 2) Record pass/fail/waive 3) Attach logs |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | — |
| **Verification** | Matrix complete |
| **Acceptance** | Applicable paths pass |
| **Evidence Required** | evidence pack |
| **Exit Criteria** | Paths done |
| **Failure / Blocker** | Fail → repair tasks |
### EXEC-P11-003 — MVP Ready Criteria evidence matrix

| Field | Content |
|-------|---------|
| **Phase** | Phase 11 |
| **Workstream** | WS-01 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Map each 08 §22 checkbox to evidence; mark PASS only with proof. |
| **Why** | 08 §22 authoritative MVP Ready |
| **Preconditions** | EXEC-P11-002 |
| **Dependencies** | EXEC-P11-002  |
| **SoT** | 08 §22 |
| **Repository Evidence** | — |
| **Scope** | Fill §32 matrix statuses |
| **Non-Scope** | Do not invent new MVP definition |
| **Implementation Steps** | 1) Walk criteria 2) Link task evidence 3) Commerce/Coins/K8s rules enforced |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | 08 text |
| **Verification** | All required PASS or Exception filed |
| **Acceptance** | MVP Ready claimable only if matrix OK |
| **Evidence Required** | §32 filled |
| **Exit Criteria** | Phase 11 exit |
| **Failure / Blocker** | Any FAIL → not Ready |
### EXEC-P11-004 — Regression: five-tab IA + For You≠Player + Controls

| Field | Content |
|-------|---------|
| **Phase** | Phase 11 |
| **Workstream** | WS-01 |
| **Type** | VERIFICATION |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | Confirm DEC-003 IA and Player controls behavior not regressed. |
| **Why** | 05 UI; DEC-003 |
| **Preconditions** | EXEC-P11-002 |
| **Dependencies** | EXEC-P11-002  |
| **SoT** | DEC-003; 05 |
| **Repository Evidence** | shell.dart; player; for_you |
| **Scope** | Manual/automated regression |
| **Non-Scope** | No Discover tab restore |
| **Implementation Steps** | 1) Tabs 2) Watch Full path 3) Controls visibility per 05 |
| **Existing files** | shell.dart |
| **New files** | — |
| **Untouched** | discover_screen unused |
| **Verification** | Regression pass |
| **Acceptance** | IA preserved |
| **Evidence Required** | evidence |
| **Exit Criteria** | Hardening OK |
| **Failure / Blocker** | — |

## 22. Phase 12 Execution Tasks

> Post-MVP container only. Priority lists live in 08 §19 — do not duplicate backlog here. Create EXEC tasks only when Owner pulls an item post-MVP.
### EXEC-P12-001 — Post-MVP backlog intake (no auto-implement)

| Field | Content |
|-------|---------|
| **Phase** | Phase 12 |
| **Workstream** | WS-14 |
| **Type** | DECISION/BLOCKER |
| **Seriality** | SERIAL |
| **Status** | BACKLOG |
| **Objective** | When Owner selects a §19 P1/P2/Future item, spawn concrete EXEC tasks; until then keep container idle. |
| **Why** | 08 Phase 12 container |
| **Preconditions** | MVP Ready |
| **Dependencies** | EXEC-P11-003  |
| **SoT** | 08 §18/§19 |
| **Repository Evidence** | — |
| **Scope** | Process only |
| **Non-Scope** | No K8s; no algorithm unless tasked |
| **Implementation Steps** | 1) Wait Owner 2) Create child tasks 3) Execute under same rules |
| **Existing files** | — |
| **New files** | — |
| **Untouched** | 08 frozen |
| **Verification** | Idle until Owner |
| **Acceptance** | No speculative work |
| **Evidence Required** | note |
| **Exit Criteria** | N/A until post-MVP |
| **Failure / Blocker** | Do not auto-start K8s/Coins/Rec |

---

## 23. Dependency DAG

```text
Phase 0: EXEC-P0-001 → EXEC-P0-002 → EXEC-P0-005; EXEC-P0-003 ∥ EXEC-P0-004
Phase 1: [Phase 0] → EXEC-P1-001 (TEMP stack) → EXEC-P1-002 → EXEC-P1-003;
         EXEC-P1-004 ∥ EXEC-P1-002; EXEC-P1-004 → EXEC-P1-005 → EXEC-P1-006 → EXEC-P1-007;
         EXEC-P1-008 (EXEC-P1-003 + EXEC-P1-004)
Phase 2: EXEC-P2-001 → EXEC-P2-002 → EXEC-P2-003 → EXEC-P2-004 → EXEC-P2-005 → EXEC-P2-006
Phase 3: EXEC-P3-002 ∥; EXEC-P3-001 (GATE) → EXEC-P3-003 → EXEC-P3-004 → EXEC-P3-005 → EXEC-P3-006
Phase 4: (Phase 2 + Phase 3) → EXEC-P4-001 → EXEC-P4-002 → EXEC-P4-003 → EXEC-P4-004 → EXEC-P4-006; EXEC-P4-005 ∥
Phase 5: EXEC-P5-001 → EXEC-P5-002 → EXEC-P5-003 → EXEC-P5-004 → EXEC-P5-005
Phase 6: EXEC-P6-001 (GATE) → EXEC-P6-002 → EXEC-P6-003 → EXEC-P6-004 → EXEC-P6-005
Phase 7: EXEC-P7-001 (GATE) → EXEC-P7-002 (only if Enabled)
Phase 8: (Phase 1 + Phase 2) → EXEC-P8-001 → EXEC-P8-002 → EXEC-P8-003 → EXEC-P8-004
Phase 9: (Phase 2) → EXEC-P9-001 → EXEC-P9-002; EXEC-P9-003 needs EXEC-P4-006
Phase 10: EXEC-P10-001 early; EXEC-P10-002 GATE; EXEC-P10-003 optional
Phase 11: needs applicable Phase 2–9 → EXEC-P11-001 → EXEC-P11-002 → EXEC-P11-003 → EXEC-P11-004
Phase 12: after MVP Ready only → EXEC-P12-001
```

**Critical serial spine (single executor):**  
Phase 0 → Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → (Phase 6 ∥ Phase 8 ∥ Phase 9 Feed) → Phase 9 联调 → Phase 11

---

## 24. Parallel Execution Rules

| Parallel-safe | Notes |
|---------------|-------|
| Client HTTP (EXEC-P1-004) ∥ API scaffold (EXEC-P1-002) | After Phase 0 |
| Admin scaffold (EXEC-P8-001) ∥ Commerce (EXEC-P6-001; EXEC-P6-002; EXEC-P6-003; EXEC-P6-004; EXEC-P6-005) | After Catalog model |
| For You Feed (EXEC-P9-001 / EXEC-P9-002) ∥ Progress (Phase 5) | After Phase 2; 联调 waits Phase 4 |
| Media POC note (EXEC-P4-005) ∥ Access wire | |
| Observability logs (EXEC-P10-001) ∥ feature work | After health |

Do **not** assume multiple developers. Prefer serial spine when unsure.

---

## 25. Flutter Execution Map

| Concern | Evidence / Target |
|---------|-------------------|
| Architecture | Screen-centric + PrototypeScope → add repositories/session without full rewrite |
| State | Keep PrototypeScope; add SessionController PATH TO CONFIRM |
| HTTP | New ApiClient (EXEC-P1-004) |
| Flag | useRemote (EXEC-P1-007); prod true (EXEC-P11-001) |
| Home/Search/Detail | Wire CatalogRepository (Phase 2: EXEC-P2-001; EXEC-P2-002; EXEC-P2-003; EXEC-P2-004; EXEC-P2-005; EXEC-P2-006) |
| Player | Access+Session (Phase 4); progress (Phase 5) |
| For You | Separate pipeline (Phase 9); Watch Full→Detail |
| Auth | LoginScreen wire (Phase 3) |
| My List / Member / Paywall | Phase 5 / Phase 6 |
| Tests | Extend existing 3 test files + new repo tests |
| Orphan DiscoverScreen | Do not re-enable as tab |

---

## 26. Backend Execution Map

| Step | Task | Notes |
|------|------|-------|
| Init | EXEC-P1-001; EXEC-P1-002; EXEC-P1-003 | Framework TEMP/TBD |
| Envelope/prefix | EXEC-P1-003 | `/api/v1` |
| Catalog | EXEC-P2-001; EXEC-P2-002 | |
| Auth | EXEC-P3-004 | Gate |
| Access/Playback | EXEC-P4-001; EXEC-P4-002 | |
| Progress/Lists | EXEC-P5-001; EXEC-P5-002 | |
| Membership/Commerce | EXEC-P6-002; EXEC-P6-003 | Gate |
| For You feed | EXEC-P9-001 | |
| Admin APIs | EXEC-P8-003 | |
| Observability | EXEC-P10-001 | |
| Coins | EXEC-P7-002 | Only if Enabled |

**Do not choose** cloud/CDN/PSP/IdP as CONFIRMED in code comments claiming SoT freeze.

---

## 27. Admin Execution Map

EXEC-P8-001 scaffold → EXEC-P8-002 auth separation → EXEC-P8-003 Drama/Episode TEMP publish → EXEC-P8-004 Path I.  
No invented CONFIRMED lifecycle; no advanced CMS/finance.

---

## 28. Media / Playback Execution Map

| Item | Plan |
|------|------|
| Detail→Player | Keep |
| Episode swipe / AutoNext | Keep; re-fetch Access (EXEC-P4-004) |
| Locked→Paywall | Keep entry; commerce authority Phase 6 |
| Session URL | EXEC-P4-002; network `video_player` |
| CDN/HLS | DG-MEDIA; TEMP URL OK |
| For You | Independent; not Episode Player |

---

## 29. Commerce Execution Map

```text
DG-PAY PASSED:
  Intent → Sandbox Payment → Confirm/Webhook → Grant → Access Refresh → Play
  + idempotency → may mark Commerce MVP capability

DG-PAY NOT PASSED:
  Intent Mock + Manual Grant = FALLBACK only
  ≠ Commerce Completed
  MVP Ready with Commerce excluded requires Owner MVP Scope Exception in decisions.md
```

---

## 30. Testing & Verification Plan

| Layer | Focus |
|-------|-------|
| Unit | Repo mappers; access mapping; idempotency; session |
| Widget | Home/Search/Detail/ForYou/Player smoke |
| API Contract | 07 envelope/errors/`/api/v1` |
| Integration | Catalog→Detail→Access→Play |
| E2E | Paths A–I |
| Commerce | Sandbox only when PASSED |
| Regression | Five tabs; For You≠Player |
| Authority | Remote default; no Prod Mock Access |

Existing tests to extend: `test/episode_access_test.dart`, `test/for_you_clip_test.dart`, `test/widget_test.dart`.

---

## 31. MVP Critical Path Mapping

| Path | Flow | Primary Tasks |
|------|------|---------------|
| A | Splash→Home→Detail | EXEC-P2-004; EXEC-P2-005; EXEC-P2-006 |
| B | Search→Detail | EXEC-P2-005; EXEC-P2-006 |
| C | Detail→Player→swipe | EXEC-P4-004; EXEC-P4-005; EXEC-P4-006 |
| D | Continue Watching | EXEC-P5-003; EXEC-P5-004; EXEC-P5-005 |
| E | My List | EXEC-P5-004; EXEC-P5-005 |
| F | For You→Watch Full→Detail→Player | EXEC-P9-002; EXEC-P9-003 |
| G | Locked→Paywall→Sandbox→Access→Play | EXEC-P6-003; EXEC-P6-004; EXEC-P6-005 (**PASSED only**) |
| H | Login→Me→Logout | EXEC-P3-005; EXEC-P3-006 |
| I | Admin publish→App | EXEC-P8-003; EXEC-P8-004 |

---

## 32. MVP Ready Mapping

Authoritative criteria: **08 §22** (do not redefine).

| Criterion (08 §22 summary) | Tasks | Verification | Evidence | Status |
|----------------------------|-------|--------------|----------|--------|
| Backend not NOT STARTED /api/v1 | P1–P2 | health+catalog | curls | NOT STARTED |
| Catalog default Remote | EXEC-P2-006, EXEC-P11-001 | useRemote prod | config+smoke | NOT STARTED |
| Auth available | EXEC-P3-001; EXEC-P3-002; EXEC-P3-003; EXEC-P3-004; EXEC-P3-005; EXEC-P3-006 | Path H | logs | BLOCKED (DG-AUTH) |
| Access server; no Mock Access prod | EXEC-P4-001; EXEC-P4-002; EXEC-P4-003; EXEC-P4-004; EXEC-P4-005; EXEC-P4-006; EXEC-P11-001 | Path C | tests | NOT STARTED |
| Remote Playback Session | EXEC-P4-002; EXEC-P4-003; EXEC-P4-004 | play URL | evidence | NOT STARTED |
| Progress + My List sync | EXEC-P5-001; EXEC-P5-002; EXEC-P5-003; EXEC-P5-004; EXEC-P5-005 | D/E | evidence | NOT STARTED |
| Commerce sandbox OR Exception | EXEC-P6-001; EXEC-P6-002; EXEC-P6-003; EXEC-P6-004; EXEC-P6-005 | G or Exception | DEC | BLOCKED (DG-PAY) |
| Admin publish one drama | EXEC-P8-001; EXEC-P8-002; EXEC-P8-003; EXEC-P8-004 | Path I | evidence | NOT STARTED |
| For You API + Watch Full→Detail | EXEC-P9-001; EXEC-P9-002; EXEC-P9-003 | Path F | evidence | NOT STARTED |
| Five Tab + Controls | EXEC-P11-004 | regression | evidence | NOT STARTED |
| Paths A–I applicable | EXEC-P11-002 | matrix | pack | NOT STARTED |
| K8s not required | — | DEC-004 | — | PASS (policy) |
| Coins not launched without DG-COINS | EXEC-P7-001 | UI hidden | evidence | PASS pending enforce |

---

## 33. Execution Ledger

| Task ID | Phase | Status | Dependencies | Evidence | Blocker |
|---------|-------|--------|--------------|----------|---------|
| EXEC-P0-001 | 0 | READY | — | — | — |
| EXEC-P0-002 | 0 | READY | EXEC-P0-001 | — | — |
| EXEC-P0-003 | 0 | READY | EXEC-P0-001 | — | — |
| EXEC-P0-004 | 0 | READY | EXEC-P0-001 | — | — |
| EXEC-P0-005 | 0 | BACKLOG | EXEC-P0-002 | — | — |
| EXEC-P1-001 | 1 | BACKLOG | EXEC-P0-005 | — | TEMP stack OK; prod DG-DB remains OPEN |
| EXEC-P1-002 | 1 | BACKLOG | EXEC-P1-001 | — | — |
| EXEC-P1-003 | 1 | BACKLOG | EXEC-P1-002 | — | — |
| EXEC-P1-004 | 1 | BACKLOG | EXEC-P0-005 | — | — |
| EXEC-P1-005 | 1 | BACKLOG | EXEC-P1-004 | — | — |
| EXEC-P1-006 | 1 | BACKLOG | EXEC-P1-005 | — | — |
| EXEC-P1-007 | 1 | BACKLOG | EXEC-P1-006 | — | — |
| EXEC-P1-008 | 1 | BACKLOG | EXEC-P1-003; EXEC-P1-004 | — | — |
| EXEC-P2-001 | 2 | BACKLOG | EXEC-P1-003 | — | — |
| EXEC-P2-002 | 2 | BACKLOG | EXEC-P2-001 | — | — |
| EXEC-P2-003 | 2 | BACKLOG | EXEC-P1-007; EXEC-P2-002 | — | — |
| EXEC-P2-004 | 2 | BACKLOG | EXEC-P2-003 | — | — |
| EXEC-P2-005 | 2 | BACKLOG | EXEC-P2-004 | — | — |
| EXEC-P2-006 | 2 | BACKLOG | EXEC-P2-005 | — | — |
| EXEC-P3-001 | 3 | BLOCKED | EXEC-P1-007 | — | DG-AUTH/GUEST |
| EXEC-P3-002 | 3 | READY | EXEC-P0-002 | — | — |
| EXEC-P3-003 | 3 | BACKLOG | EXEC-P3-001; EXEC-P3-002 | — | GATE (waits EXEC-P3-001) |
| EXEC-P3-004 | 3 | BACKLOG | EXEC-P1-003; EXEC-P3-001 | — | GATE (waits EXEC-P3-001) |
| EXEC-P3-005 | 3 | BACKLOG | EXEC-P3-003; EXEC-P3-004 | — | GATE (waits EXEC-P3-001) |
| EXEC-P3-006 | 3 | BACKLOG | EXEC-P3-005 | — | GATE (waits EXEC-P3-001) |
| EXEC-P4-001 | 4 | BACKLOG | EXEC-P2-002; EXEC-P3-004 | — | — |
| EXEC-P4-002 | 4 | BACKLOG | EXEC-P4-001 | — | — |
| EXEC-P4-003 | 4 | BACKLOG | EXEC-P4-001; EXEC-P1-007 | — | — |
| EXEC-P4-004 | 4 | BACKLOG | EXEC-P4-002; EXEC-P4-003 | — | — |
| EXEC-P4-005 | 4 | BACKLOG | EXEC-P4-002 | — | — |
| EXEC-P4-006 | 4 | BACKLOG | EXEC-P4-004 | — | — |
| EXEC-P5-001 | 5 | BACKLOG | EXEC-P3-004; EXEC-P4-001 | — | — |
| EXEC-P5-002 | 5 | BACKLOG | EXEC-P5-001 | — | — |
| EXEC-P5-003 | 5 | BACKLOG | EXEC-P5-001; EXEC-P4-004 | — | — |
| EXEC-P5-004 | 5 | BACKLOG | EXEC-P5-002; EXEC-P5-003 | — | — |
| EXEC-P5-005 | 5 | BACKLOG | EXEC-P5-004 | — | — |
| EXEC-P6-001 | 6 | BLOCKED | EXEC-P3-006 | — | DG-PAY |
| EXEC-P6-002 | 6 | BACKLOG | EXEC-P3-004 | — | GATE (waits EXEC-P6-001) |
| EXEC-P6-003 | 6 | BACKLOG | EXEC-P6-001; EXEC-P6-002; EXEC-P4-001 | — | GATE (waits EXEC-P6-001) |
| EXEC-P6-004 | 6 | BACKLOG | EXEC-P6-003; EXEC-P4-003 | — | GATE (waits EXEC-P6-001) |
| EXEC-P6-005 | 6 | BACKLOG | EXEC-P6-004 | — | GATE (waits EXEC-P6-001) |
| EXEC-P7-001 | 7 | BLOCKED | EXEC-P6-005 | — | DG-COINS |
| EXEC-P7-002 | 7 | BACKLOG | EXEC-P7-001 | — | DEPENDENT — only if DG-COINS Enabled |
| EXEC-P8-001 | 8 | BACKLOG | EXEC-P1-002; EXEC-P2-002 | — | — |
| EXEC-P8-002 | 8 | BACKLOG | EXEC-P8-001 | — | — |
| EXEC-P8-003 | 8 | BACKLOG | EXEC-P8-002; EXEC-P2-001 | — | — |
| EXEC-P8-004 | 8 | BACKLOG | EXEC-P8-003; EXEC-P2-006 | — | — |
| EXEC-P9-001 | 9 | BACKLOG | EXEC-P2-002 | — | — |
| EXEC-P9-002 | 9 | BACKLOG | EXEC-P9-001; EXEC-P1-007 | — | — |
| EXEC-P9-003 | 9 | BACKLOG | EXEC-P9-002; EXEC-P4-006 | — | — |
| EXEC-P10-001 | 10 | BACKLOG | EXEC-P1-003 | — | — |
| EXEC-P10-002 | 10 | BLOCKED | EXEC-P3-006 | — | DG-PUSH |
| EXEC-P10-003 | 10 | BACKLOG | EXEC-P10-001 | — | — |
| EXEC-P11-001 | 11 | BACKLOG | EXEC-P2-006; EXEC-P4-006; EXEC-P5-005; EXEC-P9-002 | — | — |
| EXEC-P11-002 | 11 | BACKLOG | EXEC-P11-001; EXEC-P6-005; EXEC-P8-004; EXEC-P9-003; EXEC-P3-006 | — | — |
| EXEC-P11-003 | 11 | BACKLOG | EXEC-P11-002 | — | — |
| EXEC-P11-004 | 11 | BACKLOG | EXEC-P11-002 | — | — |
| EXEC-P12-001 | 12 | BACKLOG | EXEC-P11-003 | — | Owner intake / post-MVP |

**Update rule:** On every task DONE, update this table row + evidence column. Do not mark DONE without verification.

---

## 34. Blockers / Owner Decisions

| Blocker ID | Gate / Topic | Blocks Tasks | Status |
|------------|--------------|--------------|--------|
| BLK-001 | DG-AUTH login method | EXEC-P3-001 and subsequent production auth tasks | OPEN |
| BLK-002 | DG-GUEST policy | Anonymous catalog scope | OPEN |
| BLK-003 | DG-PAY provider / sandbox | Path G Commerce Completed | OPEN |
| BLK-004 | DG-COINS enablement | EXEC-P7-002 | OPEN / DEPENDENT |
| BLK-005 | DG-MEDIA CDN/protocol | Deep streaming | OPEN (URL TEMP OK) |
| BLK-006 | DG-PUSH provider | Production push | OPEN |
| BLK-007 | DG-DB **production** DB Decision | CONFIRMED production DB only (TEMP stack via EXEC-P1-001 does **not** require Owner) | OPEN (TEMP allowed) |
| BLK-008 | DG-VERSION conflicts | Spec vs 建设方案 | OPEN per 08 |

**MVP Scope Exception (Commerce):** Only Owner may file in `context/decisions.md` if declaring MVP Ready without Commerce Completed.

---

## 35. Change Control

| Class | Cursor may? | Record |
|-------|-------------|--------|
| Implementation Decision | Yes | Ledger notes |
| Change Request (BR/API/Arch/08) | **No** implement | STOP Owner |
| Owner Decision | Wait | decisions.md |
| SoT Change | Owner process only | Especially **08 frozen** |

---

## 36. Resume / Recovery Protocol

1. Read §33 Ledger + handover.  
2. If IN_PROGRESS/IMPLEMENTED partial: inspect git/files/tests → repair → verify → DONE or BLOCKED.  
3. Never blind-continue.  
4. If repo diverged from audit: re-evidence paths; update task Expected Files with PATH TO CONFIRM.  
5. If SoT conflict appears: STOP; do not edit 08.  
6. Recalculate READY; continue.

---

## 37. Consistency Audit

| Check | Result |
|-------|--------|
| 08 unchanged by this task | **PASS** (09 mechanical patch only; 08 untouched) |
| Phase numbers = 08 (0–12) | **PASS** |
| P0/P1/P2 ≠ Phase | **PASS** |
| Tasks trace to 08/SoT | **PASS** |
| Paths evidence-based | **PASS** |
| Mock/Remote rules | **PASS** |
| Access server authoritative | **PASS** |
| For You ≠ Player; Watch Full→Detail | **PASS** |
| Commerce / DG-PAY semantics | **PASS** |
| Coins DG-dependent | **PASS** |
| K8s Deferred | **PASS** |
| Providers TBD | **PASS** |
| No fake DONE | **PASS** |
| MVP from 08 §22 | **PASS** |
| Resume capable | **PASS** |
| Autonomous ordinary fixes | **PASS** |
| Stop conditions defined | **PASS** |
| Verification per significant task | **PASS** |
| No human prompt-per-task required | **PASS** |

---

## 38. Change History

| Date | Change |
|------|--------|
| 2026-08-29 | **v1.0 ACTIVE** — Initial Development Execution Plan from repository evidence + frozen 08 operationalization |
| 2026-08-29 | **FINAL MECHANICAL PATCH** — Canonical Task ID consistency in DAG/Ledger/Maps; TEMP Engineering Decision (framework/HTTP/dev DB) no longer Owner-blocks; EXEC-P1-001 TEMP path |
| 2026-08-29 | **CANONICAL REFERENCE CLEANUP** — Expand Execution Ledger to 58 Canonical rows matching Registry; normalize Dependencies `;` separators; expand wildcard/range Task refs; restore EXEC-P0-003 field integrity |

---


## 39. Validation Notes (CANONICAL REFERENCE CLEANUP)

| Check | Result |
|-------|--------|
| Char-array Dependencies | **PASS** — none |
| Non-Canonical `P0-xxx` / `P1-xxx` Task refs | **PASS** — none |
| All Task IDs `EXEC-Px-xxx` | **PASS** — 58 unique |
| Dependencies ⊆ Registry; no self-deps | **PASS** |
| Execution Ledger ↔ Registry (58 rows, deps match) | **PASS** |
| Dependency Graph Canonical IDs | **PASS** |
| Wildcard `EXEC-P*-*` / collapsed ledger rows | **PASS** — expanded |
| Priority P0/P1/P2 not mis-converted | **PASS** |
| Phase 0–12 not renumbered | **PASS** |
| 00–08 unmodified | **PASS** |
| No EXEC / Flutter / Backend / Admin execution | **PASS** |

---
# End of Development Execution Plan

**Next Cursor action (after this patch):** Execute `EXEC-P0-001` (READY). Do not modify `docs/08-development-plan.md`. This patch did **not** execute any EXEC task.
