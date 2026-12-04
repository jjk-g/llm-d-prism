# Prism Leaderboard API & Ranking Contract

**Status:** Draft  
**Target Surface:** `server/results/` (Results Store API) & `src/hooks/` (Prism 3.0 UI)  
**Scope:** Define grouping, SLO-constrained ranking, and read-API semantics so autonomous benchmark runners (e.g., `llm-d-agent-suite`) and human contributors can publish verified performance champions to a unified Leaderboard in `llm-d/llm-d-prism`.

---

## 1. Repository & Branch Baseline

Because the Results Store and Benchmark Report v0.2 (`brv02`) schemas are developed in upstream feature PRs (including Prism 3.0 / PR #205 and the Results Store branches) rather than landed on `main` today, this contract explicitly distinguishes three layers:

| Layer | Status | Relevant Paths & Schemas |
| :--- | :--- | :--- |
| **Current `main`** | Landed | `server/server.js` (config & GIQ proxy), `src/hooks/useDashboardData.jsx`, `src/utils/dataParser.js` |
| **Upstream Results Store / Prism 3.0 PRs** | Proposed (prerequisite) | `server/results/` (`PrismResultPayloadSchema`, `PrismResultContextSchema`, `GET/POST /api/results`, `POST /api/results/:runId/review`, `POST /api/results/:runId/promote`), `experiment_id`, `experiment_label`, `baseline_run_id`, `dco_signoff`, `agent_provenance`, and `src/utils/benchmarkReportV02Parser.js` |
| **This Leaderboard Contract** | Proposed (layered on Results Store) | `GET /api/leaderboard`, workload & SLO grouping/ranking rules, optional additive GCS summary contexts, and `src/hooks/useLeaderboard.js` |

### Goals
- Define deterministic **grouping and ranking semantics** across model, hardware, accelerator count, workload profile, campaign (`experiment_id`), and TTFT/TPOT SLO regimes.
- Specify a **read-only Leaderboard endpoint (`GET /api/leaderboard`)** compatible with the GCS custom-context indexing in `server/results/gcs.ts`.
- Define how **autonomous agent submissions** (`agent_provenance`, `targetState=submitted_pending_review|public`) integrate with review gates without breaking existing Prism views.

### Non-Goals
- Modifying `POST /api/results` or `GET /api/results` pagination/filtering contracts.
- Auto-promoting unreviewed agent runs to `public` without maintainer review or admin privileges.

---

## 2. Grouping & Ranking Semantics

### 2.1 Leaderboard Grouping Key (Slice)
Submitted runs conforming to `PrismResultPayloadSchema` (from the Results Store PRs) are grouped into comparable Leaderboard slices by the canonical 5-tuple:

```text
slice_key = (
  normalized_model_name,   // normalizeModelName(payload.model_name)
  normalized_hardware,     // normalizeHardware(payload.hardware.hardware_name)
  accelerator_count,       // payload.hardware.accelerator_count (integer >= 1)
  workload_profile,        // canonical scenario/trace name or ISL/OSL bucket
  slo_regime_key           // canonical SLO regime + stat (or encoded custom bounds)
)
```

Serialized string form (`sliceKey`):

```text
<normalized_model_name>::<normalized_hardware>::<accelerator_count>::<workload_profile>::<slo_regime_key>
```

#### Workload / Scenario Dimension (`workload_profile`)
To prevent short-prompt runs (e.g., `128/128`) from ranking head-to-head against long-context runs (e.g., `8192/1024`) on raw throughput, every slice includes `workload_profile`, derived from each stage's Benchmark Report v0.2 `scenario` block:

1. If a named workload/trace profile is present in `scenario.load.metadata.profile` (or `scenario.configuration` trace identifier), normalize to lowercase slug (e.g., `sharegpt`, `coding-8k`).
2. Otherwise, derive the canonical ISL/OSL bucket from `scenario.load.standardized.input_seq_len.value` and `output_seq_len.value` as `isl-<N>_osl-<M>` (e.g., `isl-128_osl-128`, `isl-1024_osl-256`, `isl-8192_osl-1024`).
3. If neither is present, assign `unknown`.

Optional facets (`well_lit_path`, `experiment_id`, `inference_tool`, `precision`) act as filters or display metadata rather than splitting `slice_key`.

### 2.2 SLO Regimes (TTFT & TPOT) & Canonical `slo_regime_key`
In the Results Store processing pipeline (`server/results/processing.ts` + `src/utils/benchmarkReportV02Parser.js`), `normalizeReportUnits()` normalizes stage latency statistics in `entries[].raw_report.results.request_performance.aggregate.latency` to **seconds** (`time_to_first_token` in `s`, `time_per_output_token` / `normalized_time_per_output_token` in `s/token`).

The API accepts a named preset `sloRegime` or explicit millisecond bounds (`maxTtftMs`, `maxTpotMs`), evaluated against `sloStat` (`p99` default, or `p50` | `mean`):

| `sloRegime` | Max TTFT (`time_to_first_token`) | Max TPOT (`time_per_output_token`) | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `interactive` | `<= 250 ms` (`0.25 s`) | `<= 25 ms/tok` (`0.025 s/tok`) | Real-time chat / code assist |
| `balanced` (default) | `<= 1000 ms` (`1.0 s`) | `<= 50 ms/tok` (`0.05 s/tok`) | General interactive serving |
| `batch` | `<= 5000 ms` (`5.0 s`) | `<= 100 ms/tok` (`0.10 s/tok`) | Offline / throughput-oriented |
| `custom` | `maxTtftMs` query param | `maxTpotMs` query param | Ad-hoc latency target |
| `unconstrained` | none | none | Peak raw throughput |

**Canonical `slo_regime_key` serialization** (prevents distinct custom or stat queries from colliding in `sliceKey`):
- Named presets (`interactive`, `balanced`, `batch`, `unconstrained`): `<sloRegime>:<sloStat>` (e.g., `balanced:p99`, `interactive:p50`).
- Custom bounds (`sloRegime=custom`): `custom:stat=<sloStat>,ttft=<maxTtftMs|unbounded>ms,tpot=<maxTpotMs|unbounded>ms` (e.g., `custom:stat=p99,ttft=500ms,tpot=30ms`, `custom:stat=p50,ttft=unbounded,tpot=40ms`).

### 2.3 Stage Selection & Ranking Algorithm
Each submitted run bundle contains one or more load stages (`entries: PrismStageEntry[]`). To score a run within a slice:

1. **Filter qualifying stages:** Keep stages in `entries[]` matching the slice's `workload_profile` where:
   - `latency.time_to_first_token[sloStat] <= maxTtftSec` (if bounded), and
   - `(latency.time_per_output_token[sloStat] ?? latency.normalized_time_per_output_token[sloStat]) <= maxTpotSec` (if bounded).
   - If a run has **zero** qualifying stages under the active SLO regime, it is excluded by default; when `includeDisqualified=true`, it is returned after all ranked entries in its slice with `sloSatisfied: false` and `rank: null` (reporting its highest-throughput stage metrics for inspection).
2. **Select best stage per run:** Among qualifying stages, select the stage maximizing `rankBy`:
   - `throughput_per_accelerator` *(default)*: `output_token_rate / accelerator_count` (tok/s/chip)
   - `throughput`: aggregate `output_token_rate` (tok/s)
   - `requests_per_second`: aggregate `request_rate` (req/s)
3. **Campaign (`experiment_id`) deduplication:**
   - When `dedupeBy=experiment` *(default)*, runs sharing the same non-null `experiment_id` within a slice collapse to a single **campaign champion** (the highest-ranked qualifying run in that `experiment_id`), while reporting `campaignRunCount` and `baselineDeltaPct`.
   - `baselineDeltaPct` is computed as `((championMetric - baselineMetric) / baselineMetric) * 100` using the same `rankBy` metric from `baseline_run_id`. It is **`null`** whenever `baseline_run_id` is absent, inaccessible to the caller, lacks a qualifying stage under the active SLO regime, or has zero baseline throughput.
   - When `dedupeBy=none`, every qualifying `runId` is ranked individually.
4. **Deterministic tie-breaking:** If two entries tie on the primary metric (within `1e-6`), break ties by:
   1. Lower qualifying stage TPOT (`sloStat`)
   2. Lower qualifying stage TTFT (`sloStat`)
   3. More recent `submitted_at` timestamp
   4. Lexicographically ascending `runId`

---

## 3. Read API Contract: `GET /api/leaderboard`

### 3.1 Route Registration & Auth
Registered on `resultsRouter` in `server/results/index.ts` (before wildcard routes):

```http
GET /api/leaderboard
```

- **Headers:** `X-Prism-Github-Token: <access_token>` *(optional; uses the same auth flow as `GET /api/results` via `validateGitHubToken` and `isPlaygroundMode()`)*.
- **Authorization Rules:**
  - **Guest / Standard User:** Only `public` and `promoted` runs are ranked by default. When `includePending=true`, only the caller's own `submitted_pending_review` runs are additionally included (marked `provisional: true`).
  - **Admin / Playground Mode:** Passing `includePending=true` includes all `submitted_pending_review` runs alongside public champions (marked `provisional: true`).
  - `unlisted`, `staged`, `changes_requested`, and `rejected` runs are **never** included in Leaderboard responses.

### 3.2 Query Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `model` | `string` | *(all)* | Filter by `model_name` (exact or normalized match). |
| `hardware` | `string` | *(all)* | Filter by `hardware_name` (e.g., `H100`, `B200`, `TPU-v6e`). |
| `acceleratorCount` | `integer` | *(all)* | Exact accelerator count filter (`>= 1`). |
| `workloadProfile` | `string` | *(all)* | Filter by canonical `workload_profile` (e.g., `isl-1024_osl-256`, `sharegpt`). |
| `sloRegime` | `enum` | `balanced` | `interactive \| balanced \| batch \| custom \| unconstrained`. |
| `maxTtftMs` | `number` | *(preset)* | Custom TTFT ceiling in ms (requires or implies `sloRegime=custom`). |
| `maxTpotMs` | `number` | *(preset)* | Custom TPOT ceiling in ms/tok (requires or implies `sloRegime=custom`). |
| `sloStat` | `enum` | `p99` | Latency statistic used for SLO checks: `p99 \| p50 \| mean`. |
| `rankBy` | `enum` | `throughput_per_accelerator` | Ranking objective: `throughput_per_accelerator \| throughput \| requests_per_second`. |
| `dedupeBy` | `enum` | `experiment` | `experiment` (one champion per `experiment_id` per slice) or `none` (all runs). |
| `experimentId` | `string` | *(all)* | Restrict Leaderboard view to arms belonging to a single `experiment_id`. |
| `wellLitPath` | `string` | *(all)* | Filter by `well_lit_path` (e.g., `pd-disaggregation`, `prefix-cache`). |
| `agentOnly` | `boolean` | `false` | When `true`, include only runs with non-null `agent_provenance`. |
| `includePending` | `boolean` | `false` | Include `submitted_pending_review` runs as provisional entries (subject to auth). |
| `includeDisqualified` | `boolean` | `false` | When `true`, append runs that failed the SLO envelope (`sloSatisfied: false`, `rank: null`). |
| `limit` | `integer` | `25` | Maximum total entries returned in this page (clamped to `1..100`). |
| `pageToken` | `string` | `""` | Opaque base64 cursor for pagination. |

#### Multi-Slice Ordering & Pagination
When `model`, `hardware`, `acceleratorCount`, or `workloadProfile` filters are omitted, the query may match multiple slices:
- `rank` is always computed **within each `sliceKey`** (`1, 2, ...` for qualifying entries; `null` for disqualified entries).
- The flat `entries` array is ordered deterministically by `(sliceKey ASC, sloSatisfied DESC, rank ASC NULLS LAST, runId ASC)`.
- `limit` caps the total number of entries returned per page across slices, and `pageToken` encodes the cursor into this deterministically ordered stream (matching `GET /api/results` pagination ergonomics). Callers rendering per-slice tables group the returned entries by `sliceKey`.

### 3.3 GCS Custom Context Compatibility (`server/results/gcs.ts`)
In the Results Store design (`server/results/gcs.ts`), each run is stored at `<resultsPrefix><runId>.v1.json` with GCS custom object contexts (`PrismResultContextSchema`), using `'e' + base64url` encoding (`encodeContextValue` / `decodeContextValue`) for free-form strings and single-predicate GCS `filter` pushdown.

Compatibility rules:
1. **Existing Results Store contexts reused directly:** `submission_state`, `model_name`, `hardware_name`, `accelerator_count`, `experiment_id`, `experiment_label`, `baseline_run_id`, `well_lit_path`, `github_user`, `run_label`.
2. **GCS filter pushdown:** Follow the single-predicate rule in `listResults()` — push down the most selective filter (`experiment_id`, `model_name`, `hardware_name`, or `submission_state`) to `bucket.getFiles({ filter })`, and apply remaining filters in-memory.
3. **Optional additive contexts (proposed by this contract, backward-compatible):** To avoid downloading full `.v1.json` payloads on every Leaderboard read, `writeResult()` MAY attach optional summary contexts (ignored by existing `GET /api/results` callers):
   - `agent_name`: `encodeContextValue(payload.agent_provenance.agent_name)` (when present)
   - `workload_profile`: `encodeContextValue(primaryWorkloadProfile)`
   - `best_tput_balanced`: stringified float (precomputed `balanced:p99` throughput for fast pre-sorting)
4. **Payload hydration & caching:** For runs lacking precomputed summary contexts (or for `sloRegime=custom` / non-default `sloStat`), the Leaderboard service reads `.v1.json` payloads via `readResultPayload(runId)` and caches extracted per-stage `(workload_profile, ttft, tpot, throughput, request_rate)` summaries in an in-memory TTL/ETag cache keyed by `(runId, objectGeneration)`.

### 3.4 Response JSON Schema (`200 OK`)

```json
{
  "generatedAt": "2026-12-04T21:30:00.000Z",
  "query": {
    "sloRegime": "balanced",
    "maxTtftMs": 1000,
    "maxTpotMs": 50,
    "sloStat": "p99",
    "rankBy": "throughput_per_accelerator",
    "dedupeBy": "experiment",
    "includePending": false,
    "includeDisqualified": false
  },
  "entries": [
    {
      "rank": 1,
      "sloSatisfied": true,
      "sliceKey": "llama-3.3-70b-instruct::H100::8::isl-1024_osl-256::balanced:p99",
      "runId": "3f8c2a1e-4b7d-4e9a-9c21-1234567890ab",
      "runLabel": "vllm-pd-disagg-iter-14",
      "state": "public",
      "provisional": false,
      "modelName": "meta-llama/Llama-3.3-70B-Instruct",
      "normalizedModelName": "llama-3.3-70b-instruct",
      "hardware": {
        "hardwareName": "H100",
        "acceleratorCount": 8
      },
      "workload": {
        "workloadProfile": "isl-1024_osl-256",
        "inputTokens": 1024,
        "outputTokens": 256
      },
      "wellLitPath": "pd-disaggregation",
      "stack": {
        "inferenceTool": "vllm",
        "inferenceToolVersion": "v0.8.2",
        "benchmarkHarness": "inference-perf",
        "benchmarkHarnessVersion": "v0.5.0"
      },
      "campaign": {
        "experimentId": "exp-pd-disagg-2026-q4",
        "experimentLabel": "P/D Disaggregation Optimization Q4",
        "baselineRunId": "9a1b2c3d-0000-4000-8000-abcdef012345",
        "campaignRunCount": 14,
        "baselineDeltaPct": 28.4
      },
      "metrics": {
        "qualifyingStageIndex": 3,
        "throughputPerAccelerator": 612.5,
        "outputTokensPerSecond": 4900.0,
        "requestsPerSecond": 19.6,
        "ttftMs": { "mean": 182.4, "p50": 165.0, "p99": 410.2 },
        "tpotMs": { "mean": 28.1, "p50": 27.4, "p99": 44.8 }
      },
      "author": {
        "username": "llm-d-bench-bot"
      },
      "agentProvenance": {
        "agent_name": "llm-d-agent-suite",
        "tool_version": "prism-cli/0.2.0",
        "harness": "inference-perf",
        "harness_version": "v0.5.0",
        "commit_sha": "a1b2c3d4e5f6",
        "job_url": "https://ci.example.org/runs/42"
      },
      "verification": {
        "dcoSigned": true
      },
      "submittedAt": "2026-12-04T20:15:00.000Z"
    }
  ],
  "totalMatching": 1,
  "nextPageToken": null
}
```

### 3.5 Error Responses
- `400 Bad Request`: Invalid `sloRegime`, negative/NaN `maxTtftMs`/`maxTpotMs`, or invalid `rankBy`/`sloStat`/`dedupeBy`.
- `401 Unauthorized`: Malformed or expired `X-Prism-Github-Token` when supplied.
- `500 Internal Server Error`: GCS read failure (`{ "error": "Failed to build leaderboard", "details": "..." }`).

---

## 4. Autonomous Agent Integration & Backward Compatibility

### 4.1 Submission & Approval Lifecycle (`targetState`)
Autonomous benchmark runners (e.g., `llm-d-agent-suite` via the Results Store CLI) continue submitting through `POST /api/results?targetState=<state>` (`server/results/routes/submit.ts`):

1. **Default autonomous submission (`targetState=submitted_pending_review`):**
   - Validated by `processSubmission()` (`server/results/processing.ts`) and persisted with `agent_provenance`, `experiment_id`, `baseline_run_id`, and `dco_signoff` (note: PII scrubbing remains a local client-side preflight check and is not a server-verified payload field in `PrismResultPayloadSchema`).
   - Excluded from the default public Leaderboard until a maintainer approves the run to `public` or `promoted` via **`POST /api/results/:runId/review`** (admin-only outside playground mode).
   - *(Lifecycle note: `POST /api/results/:runId/promote` is the **owner** route for moving a contributor's own `unlisted`, `changes_requested`, or `rejected` run into `submitted_pending_processing` / `submitted_pending_review`; it does not grant maintainer approval.)*
   - Visible immediately in staging/review views via `GET /api/leaderboard?includePending=true` (for admins or the submitting identity) with `provisional: true`.
2. **Trusted automated / admin publishing (`targetState=public`):**
   - Retains the admin-only gate in `submitResultsHandler` (`403 Forbidden` for non-admin tokens outside playground mode).
   - Once written as `public`, the run is eligible for the default Leaderboard on the next read.

### 4.2 Provenance & Attribution
- `agentProvenance` is surfaced from `PrismResultPayload.agent_provenance` (`AgentProvenanceSchema`) so the UI can render an "Autonomous Runner" badge, link to `job_url` / `commit_sha`, and filter via `agentOnly=true`.
- Human submissions have `agentProvenance: null` and rank identically alongside agent runs under the same workload and SLO rules.

### 4.3 Non-Breaking Guarantees for Existing Prism Views
- **No breaking schema changes:** The Results Store PRs introduce `experiment_id`, `experiment_label`, `baseline_run_id`, `dco_signoff`, and `agent_provenance` on `PrismResultPayloadSchema`. Any additive GCS custom context keys introduced by this contract are optional (`z.object({ value: z.string() }).optional()`).
- **Isolated API & hook surface:** Existing views (`src/hooks/useDashboardData.jsx`, `GET /api/results`, `GET /api/results/:runId`) are untouched. The Leaderboard UI consumes `GET /api/leaderboard` through a dedicated read-only hook (e.g., `src/hooks/useLeaderboard.js`) that shares `X-Prism-Github-Token` auth headers and links each Leaderboard row to `/api/results/:runId` for full Pareto curve inspection.

---

## 5. Verification Plan (Follow-Up Implementation)
When implementing `server/results/routes/leaderboard.ts` and `src/hooks/useLeaderboard.js` on top of the Results Store branch:
1. Unit-test `workload_profile` extraction, SLO stage filtering (`includeDisqualified=false|true`), canonical `sliceKey` serialization (including `sloRegime=custom`), multi-slice ordering/pagination, tie-breaking, and `experiment_id` champion deduplication (including `baselineDeltaPct` null-handling).
2. Unit-test authorization isolation ensuring `submitted_pending_review` and `unlisted` runs never leak to unauthenticated `GET /api/leaderboard` callers.
3. Verify backward compatibility with existing Results Store tests (`submit.test.js`, `delete.test.js`, `exporter.test.ts`, and `src/tests/agentToolingBackend.test.jsx`).
