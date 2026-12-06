# `@smart-science/openalex`

[![Test](https://github.com/smart-science/openalex-js/actions/workflows/test.yml/badge.svg)](https://github.com/smart-science/openalex-js/actions/workflows/test.yml)
[![Package](https://github.com/smart-science/openalex-js/actions/workflows/package.yml/badge.svg)](https://github.com/smart-science/openalex-js/actions/workflows/package.yml)
[![Bun](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsmart-science%2Fopenalex-js%2Fmain%2Fpackage.json&query=%24.engines.bun&label=Bun&logo=bun&color=blue)](https://bun.sh)
[![Node.js](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsmart-science%2Fopenalex-js%2Fmain%2Fpackage.json&query=%24.engines.node&label=Node.js&logo=nodedotjs&color=blue)](https://nodejs.org)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Resolve a DOI or OpenAlex work ID to its full OpenAlex work record, download hosted full-text PDFs and TEI XML, and query daily API budget status. Requests never throw; `createOpenAlex` throws once on invalid configuration.

- **Single runtime dependency**: `smart-limit` for rate-limited request queues; everything else uses standard `fetch`, `AbortController`, and `setTimeout`.
- **Result envelope**: Every request returns `{ ok: true, data } | { ok: false, error }`. Every error shares the same seven keys (`code`, `message`, `status`, `retryable`, `retryAfterSeconds`, `budget`, `cause`).
- **Flattened + raw**: Returns a flattened `WorkRecord` (with reconstructed plaintext `abstract`, normalized bare IDs, and all open-access locations) alongside the untouched `raw` `OpenAlexWork` payload.

## Installation

```sh
bun add @smart-science/openalex     # or npm / pnpm / yarn
```

Requires Node.js ≥ 22.12 or Bun ≥ 1.3. Published as native ESM with bundled TypeScript declarations; CommonJS callers load it through Node's native `require(esm)`. Bun resolves `src/` directly; other runtimes use `dist/`.

## Quickstart

```ts
import { createOpenAlex } from '@smart-science/openalex';

// Create one client per API key and share it so concurrent calls share the rate limiter
const openalex = createOpenAlex({ apiKey: process.env.OPENALEX_API_KEY });

const res = await openalex.fetchDoi('10.1038/nature12373');

if (!res.ok) {
  // Same seven keys on every error — no narrowing needed
  console.error(res.error.code, res.error.message, res.error.status, res.error.retryable);
} else {
  const { requestedDoi, record, raw, budget } = res.data;

  requestedDoi;           // '10.1038/nature12373' (normalized lookup DOI)
  record.id;              // 'W2159974629' (canonical bare work ID, never null)
  record.doi;             // '10.1038/nature12373' (work's DOI per OpenAlex; may differ when merged)
  record.title;           // string | null
  record.abstract;        // string | null (reconstructed plaintext)
  record.authors;         // readonly string[]
  record.oa_locations;    // readonly OaLocationRecord[]
  record.has_content_pdf; // boolean (OpenAlex hosts a downloadable PDF)
  raw;                    // untouched OpenAlexWork payload
  budget;                 // { cost_usd, daily_remaining_usd, daily_budget_usd, prepaid_remaining_usd, resets_in_seconds } | null
}
```

All requests go through a client from `createOpenAlex`. Create one client per API key and reuse it: two clients with the same key do not coordinate rate limits, and there are no standalone request functions.

## Single Lookups

Look up a single work with `fetchDoi(doi, options?)` or `fetchWorkById(workId, options?)`:

```ts
// All DOI forms resolve identically
await openalex.fetchDoi('10.1038/nature12373');
await openalex.fetchDoi('doi:10.1038/nature12373');
await openalex.fetchDoi('https://doi.org/10.1038/nature12373');
await openalex.fetchDoi('  10.1038/NATURE12373  ');

// Work IDs accept bare IDs or OpenAlex URLs
const byId = await openalex.fetchWorkById('W2159974629');
await openalex.fetchWorkById('https://openalex.org/W2159974629');
```

- `fetchDoi` returns `WorkData`: `{ requestedDoi, record, raw, budget }`.
- `fetchWorkById` returns `WorkIdData`: `{ requestedId, record, raw, budget }`. If OpenAlex merged the work into another ID, `record.id` holds the surviving ID while `requestedId` keeps the normalized input.

### Identifier Normalization

- **DOIs**: Trims surrounding whitespace, strips `doi:` labels and resolver URLs (`doi.org`, `dx.doi.org`), and converts to lowercase. Suffixes are kept verbatim (no punctuation stripping or percent-decoding). Invalid DOIs fail immediately with `INVALID_DOI` without a network request.
- **Work IDs**: Accepts bare `W<digits>` IDs (case-insensitive) or `http(s)://` OpenAlex URLs (`openalex.org`, `www.openalex.org`, `api.openalex.org`, with optional `/works/`), returning an uppercase `W...` ID. Query strings, hashes, and trailing slashes are stripped from OpenAlex URLs only (bare `'W123/'` fails). Invalid IDs fail immediately with `INVALID_ID` without a network request.

Methods do not use `this` and are safe to destructure:

```ts
const { fetchDoi, fetchWorkById, fetchContent, fetchBudget } = openalex;
```

## Batch Lookups

Pass an array of strings to `fetchDoi` or `fetchWorkById` for batch lookups. A string returns `Result`; an array returns `BatchResult`.

```ts
const res = await openalex.fetchDoi([
  '10.1038/nature12373',
  '10.1103/physrev.109.1492',
  'invalid-doi',
  '10.9999/does-not-exist',
]);

if (!res.ok) {
  // Whole-batch failure: invalid options/rename map, or every input in a non-empty batch failed
  console.error('Batch failed:', res.error.code, res.error.message);
} else {
  const { works, errors, requests, budget } = res.data;

  // Resolved works (keyed by original input string)
  for (const [doi, work] of Object.entries(works)) {
    if (work === null) {
      console.log(`${doi} not found in OpenAlex (HTTP 404)`);
    } else {
      console.log(`${doi} -> ${work.record.id}: ${work.record.title}`);
    }
  }

  // Failed inputs (keyed by original input string)
  for (const [doi, error] of Object.entries(errors)) {
    console.error(`${doi} failed: ${error.code} (${error.message})`);
  }

  console.log(requests); // { list: 1, single: 1 }
  console.log(budget);   // summed cost and remaining budget headers
}
```

### Batch Behavior

- **Clean partition**: Every input appears in either `works` or `errors`, never both. An empty array `[]` returns `ok: true` with empty `works` and `errors`.
- **404 is an answer, not an error**: Works not found in OpenAlex yield `works[input] === null`.
- **Validation failures**: Invalid inputs (`INVALID_DOI`, `INVALID_ID`) go directly into `errors[input]` without a network call.
- **No partial records**: If OpenAlex truncates `authorships` or `locations` at 100 entries in a list response, the client refetches that work individually. If the refetch fails, the input goes to `errors` rather than returning truncated data.
- **List queries & pagination**: Up to 100 values per filter request (1 credit per page). When a query matches more than 100 works (e.g. preprints and published versions), subsequent pages are fetched automatically and counted in `requests.list` and `budget`. If a later page fails, works already read are kept; remaining keys in that chunk receive the error, or fall back to single lookups for non-shared errors (HTTP 400, 404, `PARSE`).
- **Local matching & disambiguation**: Results match inputs by canonical work ID or DOI (including secondary DOIs in `locations`). When one DOI matches multiple works, the work whose primary DOI matches wins, then highest `cited_by_count`, then lowest numeric W ID. For such duplicates, `strategy: 'single'` can return a different work.
- **Deduplication**: Inputs normalizing to the same identifier share one request. Repeated identical strings appear once; different spellings of the same identifier each keep their own entry. Non-string JS inputs are keyed by string form (sparse array holes by `'undefined'`) unless a valid input claims that key.
- **Fallbacks**: DOIs with characters unsafe in filter syntax (commas, pipes, whitespace) and keys missed by list queries fall back to free single lookups.
- **Batch options**:
  - `strategy: 'batch' | 'single'` (default `'batch'`): `'single'` skips list queries and resolves each key via free single lookups.
  - `fallbackOnRateLimit: boolean` (default `false`): When `true`, any `RATE_LIMITED` list failure falls back to free single lookups for the remaining keys.
  - `singleBelow: number` (default `0`): Sends any list chunk with fewer than `singleBelow` keys as free single lookups instead of a paid list request (e.g. `singleBelow: 30` with 110 DOIs runs 1 list query of 100 and 10 single lookups). Ignored when `strategy: 'single'`.
- **Batch-level failures (`res.ok === false`)**: Returned when options or rename maps are invalid (`INVALID_OPTIONS`, `INVALID_RENAME`, `RENAME_COLLISION`), or when every input in a non-empty batch fails (`works` is empty). Picks the most common error (request errors take precedence over validation errors, grouped by `code` and `status`) with aggregated `budget`.

## Full-Text Downloads and Budget

OpenAlex hosts full-text PDFs and TEI XML for roughly 60 million open-access works. Both `fetchContent` and `fetchBudget` require an `apiKey` (calling either without a key returns `INVALID_OPTIONS` without making a request; a free key provides $1/day ≈ 100 downloads).

```ts
import { writeFile } from 'node:fs/promises';
import { createOpenAlex } from '@smart-science/openalex';

const oa = createOpenAlex({ apiKey: process.env.OPENALEX_API_KEY });

// fetchContent requires an OpenAlex work ID (W...)
const work = await oa.fetchDoi('10.1585/pfr.15.2402039');

if (work.ok && work.data.record.has_content_pdf) {
  const content = await oa.fetchContent(work.data.record.id);

  if (content.ok) {
    await writeFile('paper.pdf', content.data.pdf); // Uint8Array
    console.log('Download cost:', content.data.budget?.cost_usd); // $0.01
  }
}

// Download TEI XML
const tei = await oa.fetchContent('W3038568908', { format: 'xml' });
if (tei.ok) {
  console.log(tei.data.xml); // string
}

// Check remaining daily credit (free call)
const budget = await oa.fetchBudget();
if (budget.ok) {
  console.log(`Remaining: $${budget.data.daily_remaining_usd}, resets at ${budget.data.resets_at}`);
}
```

- `fetchContent(workId, options?)`:
  - `workId`: Must be a valid OpenAlex work ID; passing a DOI fails immediately with `INVALID_ID`.
  - `options.format`: `'pdf'` (default) or `'xml'`.
  - Returns `{ workId, format, pdf, xml, budget }`: exactly one of `pdf` (`Uint8Array`) and `xml` (`string`) is set; the other is `null`.
  - Successful downloads cost $0.01. Missing full text returns HTTP 404 (`NO_CONTENT`) and is unbilled.
- `fetchBudget(options?)`:
  - Queries `GET /rate-limit` free of charge.
  - Returns `BudgetStatus`: `{ daily_budget_usd, daily_used_usd, daily_remaining_usd, prepaid_remaining_usd, resets_at, resets_in_seconds }`.
- `budget` on work and content responses is `Budget | null`: `{ cost_usd, daily_remaining_usd, daily_budget_usd, prepaid_remaining_usd, resets_in_seconds }`.

## Flattened Work Record

`record` flattens the OpenAlex work into one object:

- **Underscore joining**: Nested objects flatten with underscores to any depth (e.g. `primary_location_source_display_name`, `biblio_first_page`, `open_access_oa_status`).
- **Bare identifiers**: URLs are stripped from identifiers (`id: 'W2741809807'`, `doi: '10.1038/...'`, `ids_pmid`, `authorships[i].author_id`, `topics[i].id`). `record.id` is never `null` (a 2xx body without a valid work ID returns `PARSE`).
- **Derived convenience fields**:
  - `abstract`: plaintext abstract (`string | null`), reconstructed from `abstract_inverted_index`.
  - `authors`: author display names (`readonly string[]`).
  - `authors_detailed`: `readonly AuthorRecord[]` (`name`, `orcid`, `position`, `is_corresponding`, `affiliations`, `countries`).
  - `first_author`: display name of the authorship with `author_position === 'first'`, or `null` if that entry has no name (does not fall back to the next author). Falls back to `authors[0]` only when no authorship declares `'first'`.
  - `journal`: primary venue name (`string | null`).
  - `source_type`: primary source type (`string | null`, e.g. `'journal'`, `'repository'`).
  - `pages`: formatted page range or single page (`string | null`).
  - `oa_locations`: all open-access locations from `locations` (`readonly OaLocationRecord[]`), with landing pages, PDF URLs, licenses, and versions.
  - `keyword_names`, `topic_names`, `mesh_terms`, `funder_names`: deduplicated string arrays.
- **Author alignment**: `authors` and `authors_detailed` omit unnamed authors so indices stay aligned (`authors[i] === authors_detailed[i].name`). The full list remains in `authorships`.
- **Raw payload**: The untouched upstream API response is preserved in `raw`, including any fields OpenAlex adds later.

## Field Renaming

Pass `{ newName: canonicalName }` to rename top-level `WorkRecord` fields:

```ts
const res = await openalex.fetchDoi('10.1038/nature12373', {
  rename: {
    paper_title: 'title',
    published_year: 'publication_year',
  },
});

if (res.ok) {
  res.data.record.paper_title;    // string | null (typed)
  res.data.record.published_year; // number | null (typed)
  res.data.record.journal;        // string | null (unmapped fields retained)
  // @ts-expect-error — remapped fields are removed from the type
  res.data.record.title;
}
```

- Configurable client-wide in `createOpenAlex` or per call in `fetchDoi` and `fetchWorkById`.
- Unknown source fields (`INVALID_RENAME`) are caught at both compile time and runtime; target collisions with surviving fields (`RENAME_COLLISION`) are caught at runtime. When storing a map in a separate variable, annotate it with `as const satisfies RenameMap` to keep literal return types.
- Multiple new names may map to the same source field.
- **Shared semantic map**: `SEMANTIC_MAP` maps to the field names shared with `smart-ris` records (`year`, `container_title`, `openalex_id`, …). Pass it directly as `rename`, or spread it for overrides: `rename: { ...SEMANTIC_MAP, ref_title: 'title' }`.

## Rate Limiting and Queues

All requests go through two internal `smart-limit` lanes:

- **`free` lane**: Single lookups, batch fallbacks, truncation refetches, and `fetchBudget`.
- **`paid` lane**: Batch list requests and `fetchContent` downloads.

Both lanes share global concurrency and rate limits while keeping independent pause states: exhausting your daily budget pauses the `paid` lane without blocking `free` lookups. OpenAlex allows 30 req/s with an API key and 10 req/s without; the defaults leave headroom below both.

### Limiter Configuration

Configure limits on `createOpenAlex` (per client, not per call):

| Option | Default | Description |
|---|---|---|
| `limits.rps` | `25` (with key) / `8` (without) | Requests per second |
| `limits.concurrency` | `10` | Maximum requests in flight |
| `limits.rpm` | unset | Requests per minute |
| `limits.rpd` | unset | Requests per day |
| `limits.buckets` | unset | Custom `smart-limit` `Bucket` instances (`Bucket` is re-exported) |
| `limiterOptions.maxRetries` | `4` | Retries for HTTP 408, 425, 500, and other 5xx (excluding 502/503/504) |
| `limiterOptions.retryDelayMs` | `2_000` ms (2 s) | Base exponential backoff delay |
| `limiterOptions.maxRetryDelayMs` | `300_000` ms (5 min) | Maximum exponential backoff delay |
| `limiterOptions.maxWaitMs` | `300_000` ms (5 min) | Maximum single 429 or local-limit wait, lane pause without a successful request, or total retry backoff of one request before failing (excludes time queued behind earlier calls) |

### Retries and Outages

- **HTTP 429 & local limits (`RATE_LIMITED`)**: Pauses the affected lane for `retryAfterSeconds` before retrying (does not count against `maxRetries`). A 429 or local limit (`rpd`, etc.) whose wait exceeds `maxWaitMs` fails immediately with `RATE_LIMITED` (`status: null`, `retryAfterSeconds`). While a lane is paused, incoming requests fail unsent with the remaining `retryAfterSeconds`.
- **Outages (network errors, timeouts, HTTP 502/503/504)**: Pauses the lane and sends single probe requests with exponential backoff until the service recovers. If the pause exceeds `maxWaitMs`, waiting and incoming requests fail with `NETWORK` (carrying remaining pause time in `retryAfterSeconds` when known) until the next probe.
- **Transient server errors (HTTP 408, 425, 500, and other 5xx excluding 502/503/504)**: Retried individually with exponential backoff up to `maxRetries` times without pausing the lane.
- **Client errors (400, 401, 403, 404, etc.)**: Returned immediately without retrying.

## Timeouts and Cancellation

- **Timeouts**: Default to **10 s** for metadata and budget calls (`fetchDoi`, `fetchWorkById`, `fetchBudget`) and **60 s** for content downloads (`fetchContent`). `timeoutMs` applies per attempt; pass `signal: AbortSignal.timeout(ms)` for a total deadline across queue wait and retries.
- **Cancellation**: Pass an `AbortSignal` at client creation, per call, or both:

```ts
const controller = new AbortController();
const res = await openalex.fetchDoi('10.1038/nature12373', {
  signal: controller.signal,
});

// controller.abort() -> { ok: false, error: { code: 'ABORTED', ... } }
```

Client and per-call signals are combined via `AbortSignal.any` without attaching per-call listeners to a shared signal. Aborted requests exit the queue immediately and always return `ABORTED` (never `TIMEOUT` or `NETWORK`).

## Options Reference

```ts
const openalex = createOpenAlex({
  apiKey: 'YOUR_KEY',
  timeoutMs: 15_000,
  limits: { rps: 20, concurrency: 8 },
  limiterOptions: { maxRetries: 3 },
  strategy: 'batch',
  fallbackOnRateLimit: false,
  singleBelow: 0,
});
```

| Option | Default | Scope | Notes |
|---|---|---|---|
| `apiKey` | unset | `createOpenAlex` | Printable ASCII; trimmed |
| `limits` | `{ rps: 25\|8, concurrency: 10 }` | `createOpenAlex` | Rate & concurrency limits |
| `limiterOptions` | see Limiter Configuration | `createOpenAlex` | Retry & wait caps |
| `timeoutMs` | `10_000` / `60_000` | Factory + all calls | Per-attempt timeout in ms |
| `signal` | unset | Factory + all calls | Combined with factory signal |
| `fetchFn` | `globalThis.fetch` | Factory + all calls | Custom `fetch` (tests, proxies) |
| `rename` | unset | Factory + `fetchDoi` / `fetchWorkById` | Field rename map |
| `strategy` | `'batch'` | Factory + `fetchDoi` / `fetchWorkById` | Array lookups only |
| `fallbackOnRateLimit` | `false` | Factory + `fetchDoi` / `fetchWorkById` | Array lookups; any `RATE_LIMITED` list failure |
| `singleBelow` | `0` | Factory + `fetchDoi` / `fetchWorkById` | Array lookups; non-negative integer |
| `format` | `'pdf'` | `fetchContent` | `'pdf'` or `'xml'` |

`createOpenAlex` throws `TypeError` (with the underlying `OpenAlexError` on `.cause`) on invalid configuration. Top-level unknown option keys (and factory-only keys passed per call) are ignored at runtime; unknown keys inside `limits` or `limiterOptions` fail with `INVALID_OPTIONS`.

## Error Handling

All failures return `{ ok: false, error: OpenAlexError }`. Every error has the same seven properties:

```ts
type OpenAlexError<C extends OpenAlexErrorCode = OpenAlexErrorCode> = {
  readonly code: C;
  readonly message: string;
  readonly status: number | null;
  readonly retryable: boolean;
  readonly retryAfterSeconds: number | null;
  readonly budget: Budget | null;
  readonly cause: unknown;
};
```

- `budget`: Carries upstream `X-RateLimit-*` headers whenever a response returned them (e.g. a billed list error; single-work 404s and `NO_CONTENT` 404s are unbilled). Requests refused locally while a lane is paused after a **429** inherit that 429's budget with `cost_usd: null`; outage pauses and local-limit refusals have `budget: null`.
- `retryable`: `true` for `NETWORK`, `TIMEOUT`, `RATE_LIMITED`, and HTTP 408, 425, and 5xx errors. Retryable errors have already been retried by the queue before you see them.
- `cause`: Underlying error or exception, if any. Note that `JSON.stringify` renders `Error` instances as `{}` — strip or serialize `cause` before persisting.
- Each method narrows `error.code` to its own union (`FetchDoiErrorCode`, `FetchWorkErrorCode`, `FetchContentErrorCode`, `FetchBudgetErrorCode`) so `switch (res.error.code)` checks exhaustively.

### Error Codes

| Code | Cause |
|---|---|
| `INVALID_DOI` | Input cannot be normalized to a valid DOI. No request sent. |
| `INVALID_ID` | Input is not a valid OpenAlex work ID (e.g. `W2741809807`). No request sent. |
| `INVALID_OPTIONS` | An option is invalid, or `apiKey` is missing on `fetchContent` / `fetchBudget`. No request sent. |
| `INVALID_RENAME` | Rename map references an unknown canonical field name. No request sent. |
| `RENAME_COLLISION` | Rename target collides with a surviving field. No request sent. |
| `NOT_FOUND` | HTTP 404 — OpenAlex has no record for that identifier (single lookup only; array lookups yield `works[input] === null`). |
| `NO_CONTENT` | HTTP 404 from `fetchContent` — PDF or XML unavailable for this work. Unbilled. |
| `RATE_LIMITED` | HTTP 429 or local limit wait exceeding `maxWaitMs`. `retryAfterSeconds` is set when known (`Retry-After`, daily reset, remaining pause, or local bucket wait), else `null`. |
| `AUTH` | HTTP 401 or 403 — invalid or missing API key. |
| `HTTP` | Any other non-2xx response; `message` includes a truncated body snippet. |
| `NETWORK` | Connection or DNS failure, or lane paused after an outage (`retryAfterSeconds` holds remaining pause seconds when known). |
| `TIMEOUT` | Attempt exceeded `timeoutMs`. |
| `ABORTED` | Request aborted by an `AbortSignal`. |
| `PARSE` | 2xx response body could not be parsed into expected data. |

```ts
if (!res.ok) {
  if (res.error.code === 'NOT_FOUND') {
    // Identifier is not in OpenAlex
  } else if (res.error.retryable) {
    // Retry later after res.error.retryAfterSeconds
  } else {
    // Non-retryable error (AUTH, INVALID_DOI, PARSE, etc.)
  }
}
```

## Utilities and Exports

Standalone utilities and constants:

```ts
import {
  normalizeDoi,
  normalizeWorkId,
  reconstructAbstract,
  toWorkRecord,
  applyRename,
  isFieldName,
  FIELD_NAMES,
  SEMANTIC_MAP,
  PACKAGE_VERSION,
} from '@smart-science/openalex';

normalizeDoi('https://doi.org/10.1038/nature12373'); // '10.1038/nature12373'
normalizeWorkId('https://openalex.org/W2159974629');  // 'W2159974629'
reconstructAbstract({ Hello: [0], world: [1] });      // 'Hello world'
const record = toWorkRecord(rawApiWork);              // WorkRecord | null
isFieldName('primary_location_source_display_name');  // true
```

Also exported: `MAX_FILTER_VALUES`, `API_BASE_URL`, `CONTENT_BASE_URL`, `DEFAULT_TIMEOUT_MS`, `DEFAULT_CONTENT_TIMEOUT_MS`, plus TypeScript types for `Bucket`, all `OpenAlexWork` member types, and `Flat*` record member types.

## Out of Scope

This package deliberately does not:

- Parse RIS files or validate reference data against your records
- Manage database persistence or caching
- Query OpenAlex search endpoints
- Resolve a DOI to a work ID inside `fetchContent`
- Write downloaded files to disk
- Read environment variables or `.env` files

## License

[Apache-2.0](LICENSE)
