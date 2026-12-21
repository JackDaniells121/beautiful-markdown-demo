# beautiful-markdown demo

Testing how an AI agent summary from a TUI renders on GitHub without screenshots.

- [Pull request #1](https://github.com/JackDaniells121/beautiful-markdown-demo/pull/1) — GitHub-native PR body + comment posted with `gh --attach` (adaptive SVG + collapsible text).

## Terminal-faithful SVG (committed light/dark pair)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/summary-dark.svg">
  <img alt="Terminal view of the AI summary" src="./assets/summary-light.svg">
</picture>

---

## GitHub-native Markdown (translated from omp rich blocks)

# PR Summary — Token-bucket rate limiting

**Goal:** replace the fixed-window counter with a per-key token bucket and expose standard rate limit headers. <sup>⚠️ INFERENCE</sup>

## Changes

- Added `TokenBucket` in `src/limiter.ts` with lazy refill — no background timer
- Wired middleware into `POST /v1/messages` and `POST /v1/embeddings`
- Replaced `X-RateLimit-*` with RFC 9331 `RateLimit-*` headers
- 24 new unit tests, 3 integration tests

| Metric | Value |
| --- | --- |
| p95 latency | 420 ms → **180 ms** (−57%) |
| Sustained throughput | 1.2k rps → **2.4k rps** (+100%) |
| p99 error budget used | **38%** |

> [!NOTE]
> Existing clients keep working: old headers are still sent for one minor release behind `LEGACY_RATE_LIMIT_HEADERS=1`.

> [!WARNING]
> **Breaking change**
>
> `X-RateLimit-Limit` is no longer a decimal string; use `RateLimit-Limit`. Update SDKs pinned to `@acme/client@<3.2.0`.

## Rollout

1. ✅ Add limiter module and tests
2. ✅ Wire middleware behind `RATE_LIMIT_V2` flag
3. ❌ Soak test on 8 vCPU (throughput plateau at 2.1k rps)
4. ⏳ Flip flag to default-on in production

<details>
<summary>Full benchmark output</summary>

```text
Requests      [total, rate, throughput]         6000, 1000.02, 999.71
Duration      [total, attack, wait]             6s, 5.999s, 1.2ms
Latencies     [mean, 50, 95, 99, max]           2.1ms, 1.8ms, 3.4ms, 6.2ms, 19.1ms
```

</details>

## Implementation notes

1. Refill is computed from the wall clock on each acquire, so a bucket costs two fields: `tokens` and `updatedAt`
2. Rejected requests return `429` with `Retry-After` rounded up to whole seconds
3. Keys are hashed with `sha256(apiKey)` before hitting the bucket map

| Setting | Default | Env override | Notes |
| --- | :---: | --- | --- |
| Burst | `60` | `RATE_LIMIT_BURST` | Max tokens per key |
| Refill | `1/s` | `RATE_LIMIT_REFILL_PER_SEC` | Fractional tokens allowed |
| Window | — | — | Removed; no fixed window |

> [!TIP]
> **Migration**
>
> Run `bun run migrate:rate-limit` to backfill counters, then redeploy. Takes ~40 s on production.

**Reliability**

- No timer per key
- O(1) acquire
- Bounded map with LRU eviction

**Observability**

- `rate_limit_remaining` gauge
- `rate_limit_rejected_total` counter
- Structured logs with hashed key prefix

## Example

```diff
- resp.setHeader("X-RateLimit-Remaining", remaining);
+ resp.setHeader("RateLimit-Remaining", remaining);
+ resp.setHeader("RateLimit-Reset", resetSeconds);
```

**curl**

```bash
curl -i -H "Authorization: Bearer $TOKEN" \
  -d '{"model":"fast","input":"hi"}' \
  http://localhost:3000/v1/messages
```

**TypeScript**

```ts
const res = await fetch("/v1/messages", {
  method: "POST",
  headers: { Authorization: `Bearer ${token}` },
  body: JSON.stringify({ model: "fast", input: "hi" }),
});
console.log(res.headers.get("RateLimit-Remaining"));
```

```text
├── src/
│   ├── limiter.ts
│   ├── limiter.test.ts
│   └── middleware/
│       └── rate-limit.ts
└── docs/
    └── rate-limits.md
```

**Before**

- Fixed window per minute
- `X-RateLimit-*` headers
- Burst of 2x allowed at window edge

**After**

- Continuous refill
- RFC 9331 headers
- Burst capped by bucket size

$$
H(t) = \min(B,\ H(t-1) + r \cdot \Delta t)
$$

## Verification

- `bun test src/limiter.test.ts` — 27 passed
- `bun run bench` — p95 improved 420 ms → 180 ms
