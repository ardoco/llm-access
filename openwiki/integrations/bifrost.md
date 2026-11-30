---
type: Integration
title: Bifrost Gateway Integration
description: Cross-cutting Bifrost LLM-gateway support — the util-layer Bifrost helper (BIFROST_API_KEY virtual key as bearer token plus x-bf-vk header, BIFROST_URL), provider-prefixed model names, cacheModelName prefix stripping so Bifrost shares cache files and Redis keys with native OpenAI, the chat branch of ChatModelProvider and BifrostEmbeddingCreator over the OpenAI-compatible API, and the credential-gated BifrostIntegrationTest with its bifrost.yml CI workflow.
tags: [bifrost, integration, gateway, openai-compatible, caching, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T18:21:15.831Z
sources:
  - id: openwiki-source-606719b2dc777de859e4519b
    resource: repo://.github/workflows/bifrost.yml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-5ccf2ec6bb6b16ecda9238be
    resource: repo://scripts/migrate_cache_0_3_0.py
  - id: openwiki-source-cc5a2b50d20e43f17b5eed14
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelProvider.java
  - id: openwiki-source-acfc0031619891f89bff6e82
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/BifrostEmbeddingCreator.java
  - id: openwiki-source-99c1b1a119adf90d8c3c650f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreator.java
  - id: openwiki-source-74ec3f5f99ed6a20eea5c444
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/util/Bifrost.java
  - id: openwiki-source-38a704b0c016c8a6264f5154
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/BifrostIntegrationTest.java
  - id: openwiki-source-7e60003d659d42622cedd355
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/ClearLocalCachesExtension.java
  - id: openwiki-source-4b6b4f64ed3940f2c842548e
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelProviderTest.java
  - id: openwiki-source-4a135d2165a0a7ee830a83c2
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreatorTest.java
  - id: openwiki-source-8508eb6fd9c6f6d2c451351a
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/embedding/EmbeddingRetryTest.java
  - id: openwiki-source-f159a5e43c937a689a95c1b6
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/util/BifrostTest.java
generated: { by: "openwiki/0.9.0", at: "2026-11-30T18:21:15.831Z" }
---

# Bifrost Gateway Integration

[Bifrost](https://github.com/maximhq/bifrost) is an LLM gateway that exposes an **OpenAI-compatible
API**. `llm-access` treats it as one platform on both sides of the model surface — a
`ChatModelPlatform.BIFROST` branch in the chat provider and an `EmbeddingPlatform.BIFROST` creator —
but its support is deliberately **cross-cutting**: the credential handling, the header contract, and
the cache-identity rule live in one shared helper (`edu.kit.kastel.mcse.ardoco.llm.util.Bifrost` in
the [util layer](../architecture/overview.md)), so chat and embeddings behave identically and read
the same two environment variables.

Two design decisions define the integration:

1. **Provider-prefixed model names.** Because a gateway fronts many providers, every model name
   names its provider: `openai/gpt-4o-mini` for chat, `openai/text-embedding-3-small` for
   embeddings. The prefixed name is what is sent to the gateway.
2. **Platform-neutral cache identity.** The provider prefix is *stripped* for all cache decisions
   (`Bifrost.cacheModelName`), so a Bifrost model caches under the same file name and Redis key as
   the same model used through its native platform — `openai/gpt-4o-mini` over Bifrost and
   `gpt-4o-mini` over `OPENAI` share every cached entry. This makes it possible to switch a run
   between the gateway and the native API (or between machines that use either) without re-paying
   for identical requests.

The credential contract, the two creators, the cache-identity rule, and the live test are covered
below; where Bifrost fits into the general chat and embedding machinery, the pages
[Chat Models](../chat/chat-models.md) and [Embeddings](../embeddings/embeddings.md) hold the details.

## The Bifrost helper: credentials and headers

`util/Bifrost.java` is a final utility class whose constants and static methods are the single
definition of the gateway contract, shared by chat and embeddings:

| Member | Purpose |
| --- | --- |
| `API_KEY_VARIABLE = "BIFROST_API_KEY"` | The **Bifrost virtual key** (required) |
| `URL_VARIABLE = "BIFROST_URL"` | Base URL of the OpenAI-compatible API (required) |
| `VIRTUAL_KEY_HEADER = "x-bf-vk"` | Header through which Bifrost additionally accepts the key |
| `baseUrl(environment)` | Resolves `BIFROST_URL` via `getenvNonNull` |
| `apiKey(environment)` | Resolves `BIFROST_API_KEY` via `getenvNonNull` |
| `headers(apiKey)` | Returns exactly `Map.of("x-bf-vk", apiKey)` |
| `cacheModelName(modelName)` | Strips the provider prefix for cache identity (below) |

The credential contract is:

- **Both variables are required for both chat and embeddings.** They are resolved through the
  [EnvironmentProvider](../concepts/environment-provider.md) seam with `getenvNonNull`, so a
  missing variable throws `IllegalStateException` ("environment variable BIFROST_URL is missing" /
  "…BIFROST_API_KEY is missing") at construction time of the model or creator — key without URL and
  URL without key each fail (`ChatModelProviderTest.bifrostRequiresKeyAndUrl`). For chat the check
  is eager inside `createChatModel()`; the LangChain4j client itself is only built lazily by
  [LazyChatModel](../chat/chat-models.md) on the first call, so an *invalid* key surfaces at that
  point instead.
- **The virtual key is sent twice on every request**: as the OpenAI-compatible **bearer token**
  (`apiKey(...)` on the LangChain4j builder) **and** as the custom **`x-bf-vk` header**
  (`Bifrost.headers(apiKey)`). Both the chat model and the embedding model are built this way.
- `BIFROST_URL` is the *base* URL of the API, e.g. `https://domain.tld/v1` (`sample.env`); it is
  handed to the OpenAI-compatible clients as their `baseUrl`.

Variables come from whatever `EnvironmentProvider` the configuration carries — the system
environment plus a lazy `.env` file (`SystemEnvironment`) or an in-memory map (`MapEnvironment`).
There is no static or global environment; `Bifrost` reads only through the provider it is handed.

## Chat: the BIFROST branch of ChatModelProvider

`ChatModelProvider.createChatModel()` switches over the platform; the `BIFROST` case delegates to a
private factory that reads nothing inline — it resolves both variables through the `Bifrost`
helper and returns a `LazyChatModel` over the OpenAI-compatible client:

```java
private ChatModel createBifrostChatModel() {
    String bifrostUrl = Bifrost.baseUrl(environment);
    String bifrostApiKey = Bifrost.apiKey(environment);

    return new LazyChatModel(() -> new OpenAiChatModel.OpenAiChatModelBuilder().baseUrl(bifrostUrl)
            .modelName(modelName)
            .apiKey(bifrostApiKey)
            .customHeaders(Bifrost.headers(bifrostApiKey))
            .temperature(temperature)
            .seed(seed)
            .timeout(Duration.ofMinutes(10))
            .build());
}
```

Properties of this branch, compared in the platform table on
[Chat Models](../chat/chat-models.md):

- The configured **provider-prefixed model name** (`openai/gpt-4o-mini`) is sent to the gateway
  unchanged; the prefix is only removed for cache identity (next section).
- `temperature` and `seed` from the `LlmConfiguration` are forwarded to the client, so identical
  requests are reproducible and cacheable.
- The chat client uses a **10-minute timeout**, like the Open WebUI and native-Ollama branches.
- The returned `LazyChatModel` is normally wrapped in a `CachingChatModel` whose cache comes from
  `provider.cacheParameters()` — which for Bifrost is exactly where the prefix stripping happens:

```java
public ChatCacheParameter cacheParameters() {
    String cacheModelName = platform == ChatModelPlatform.BIFROST ? Bifrost.cacheModelName(modelName) : modelName;
    return new ChatCacheParameter(cacheModelName, seed, temperature);
}
```

Every other platform uses its model name as-is in `cacheParameters()`; `BIFROST` is the single
special case. (See [Cache identity](#cache-identity-cachemodelname-and-shared-entries).)

## Embeddings: BifrostEmbeddingCreator

`BifrostEmbeddingCreator` extends the caching template-method base `CachedEmbeddingCreator` and
differs from the other creators in exactly two constructor arguments:

```java
public BifrostEmbeddingCreator(String model, EnvironmentProvider environment, CacheManager cacheManager) {
    super(model, Bifrost.cacheModelName(model), THREADS, environment, cacheManager);
}
```

- **Cache identity ≠ request name.** The base class offers a two-name constructor
  (`CachedEmbeddingCreator(model, cacheModelName, ...)`) for precisely this case: the *requested*
  model name (prefixed) is used for requests, while `EmbeddingCacheParameter` is built from
  `Bifrost.cacheModelName(model)`. That parameter alone names the cache file
  `Embedding_<model>.json` and the Redis key, so the Bifrost creator shares both with the
  `OpenAiEmbeddingCreator` for the stripped name (see [Cache Keys](../cache/cache-keys.md)).
- **40 threads**, like the OpenAI creator — the gateway is expected to take the parallel request
  load, while the Ollama, ONNX, and Open WebUI creators stay single-threaded.
- **Retry posture: retries disabled.** The embedding client is built with LangChain4j's
  OpenAI-compatible builder pointed at `BIFROST_URL`, with the bearer token plus `x-bf-vk` header
  and a **five-minute timeout**; the LangChain4j default retry behavior stays in place so that
  transient errors (429, 5xx, timeouts) surface as `RetriableException`, which
  `CachedEmbeddingCreator` rethrows instead of misattributing them to input length. The gateway
  performs its own rate limiting, so a rate limit that survives the client is final for this call.
  (`EmbeddingRetryTest` drives this policy through the Bifrost creator against a local HTTP stub.)
- The long-text fallback's tokenizer lookup handles prefixed names on its own:
  `CachedEmbeddingCreator.findEncoding` retries jtokkit with the part after the last `/` when the
  full name (e.g. `openai/text-embedding-3-small`) is unknown to the registry, so oversized inputs
  truncate correctly for Bifrost models too.

```java
@Override
protected EmbeddingModel createEmbeddingModel(String model, String... params) {
    String apiKey = Bifrost.apiKey(environment());
    return new OpenAiEmbeddingModel.OpenAiEmbeddingModelBuilder().baseUrl(Bifrost.baseUrl(environment()))
            .apiKey(apiKey)
            .customHeaders(Bifrost.headers(apiKey))
            .modelName(model)
            .timeout(Duration.ofMinutes(5))
            .build();
}
```

Like every caching creator, it receives the `CacheManager` explicitly — no default-instance
shortcut (the [no-global-environment invariant](../architecture/overview.md)).

## Cache identity: cacheModelName and shared entries

`Bifrost.cacheModelName(modelName)` derives the cache identity from a provider-prefixed name:

- It removes **everything up to and including the first `/`**:
  `openai/gpt-4o-mini` → `gpt-4o-mini`.
- It strips **only up to the first slash**: `openrouter/meta-llama/x` → `meta-llama/x` (the
  remainder is kept verbatim, including any further `/`, which the cache layer then maps to `--`
  in file names).
- A name **without `/` is returned unchanged** — so plain names behave identically on both paths.
- It throws `IllegalArgumentException` when **nothing remains** after the prefix (`openai/`),
  failing fast on a config typo instead of silently caching under an empty model name.

`BifrostTest` pins all four behaviors.

Why strip at all: the cache identity of a chat request is the model name plus seed and
temperature, and of an embedding the bare model name — **not** the platform. The platform never
appears in cache file names (`Chat_<model>_<seed>[_<temperature>].json`,
`Embedding_<model>.json`) or in the serialized JSON keys that address Redis entries. That
deliberate neutrality is what makes the sharing possible, and `cacheModelName` is what makes it
correct for Bifrost:

```mermaid
flowchart LR
    subgraph REQ["request path (prefixed)"]
        CFG["LlmConfiguration / EmbeddingConfiguration<br>openai/gpt-4o-mini"] --> GW["OpenAI-compatible client<br>BIFROST_URL + bearer + x-bf-vk"]
    end
    subgraph CACHE["cache identity (stripped)"]
        CFG2["cacheParameters() / EmbeddingCacheParameter"] --> ID["gpt-4o-mini"]
    end
    CFG --> CFG2
    ID --> FILE["Chat_gpt-4o-mini_133742243.json<br>Embedding_text-embedding-3-small.json"]
    ID --> REDIS["JSON cache key (no provider prefix)"]
    GW -. "prefixed name travels to the gateway" .-> GW2["Bifrost routes to the provider"]
```

*A Bifrost request keeps its provider prefix end to end to the gateway, while the same
configuration addresses its cache under the stripped native-platform name — the same identity an
`OPENAI`-platform configuration with `gpt-4o-mini` produces.*

Consequences to be aware of:

- **Entries are interchangeable.** A run that caches `gpt-4o-mini` answers via native OpenAI can
  be continued — or verified — through Bifrost `openai/gpt-4o-mini` with the same seed and
  temperature, and vice versa; `BifrostIntegrationTest` proves this end to end with sentinel
  caches (below). The same holds for embeddings (`bifrostCreatorSharesCacheWithOpenAi` in
  `CachedEmbeddingCreatorTest`).
- **The caveat: same name, different provider = shared cache.** Stripping is unconditional, so
  `openai/gpt-4o` and `azure/gpt-4o` (or any two providers exposing the same unprefixed name)
  share one cache identity even though they may be different models. If you route the same model
  name through two providers whose outputs should be kept apart, the cache cannot distinguish
  them — pick distinct names or accept the shared entries.
- **Requests always keep the prefix.** `modelName()` on the provider and every request to the
  gateway use the prefixed name; only cache decisions strip it.
- **Other platforms are never stripped.** An `OPENWEBUI` model name like `meta-llama/x` keeps its
  slashes in the cache identity (`ChatModelProviderTest.openWebUiCacheParametersKeepName`); the
  cache layer merely sanitizes `/` to `--` in file names. Only the `BIFROST` branch strips.

## Migrating 0.2.x caches

Version 0.3.0 renamed the local cache files (previously `<CallerClass>_<model>_…json`) and changed
the Bifrost Redis keys (the provider prefix is no longer part of them). Existing **local** cache
directories can be migrated with `scripts/migrate_cache_0_3_0.py`, which merges the old
`<Origin>_<params>.json` files into the new `Chat_`/`Embedding_` names; run it with `--dry-run`
first and check the report.

Provider-prefix stripping is an explicit option because legacy chat file names cannot tell a
Bifrost file from any other platform's file:

- `--strip-provider-prefix[=openai,ollama]` (the default value when given without `=`) strips the
  prefix from **embedding** files with `BifrostEmbeddingCreator` origin automatically, and from
  **chat** files whose parameter segment names one of the given providers.
- `--strip-provider-prefix=all` strips *any* prefix, mirroring `Bifrost.cacheModelName` in Java —
  but this also affects other platforms' model names that legitimately contain `/` (e.g. Ollama
  `hf.co/…`), so decide per directory.
- The report lists every chat file that kept a possible prefix with a NOTE telling you exactly
  which `--strip-provider-prefix` value would find it under 0.3.0.

Sources are moved to a backup directory (default `<cache-dir>/pre-0.3.0-backup`), never deleted;
do not run the script while a cache directory is in use. **Redis entries are not migrated**:
entries written for Bifrost models by 0.2.1 carry the provider prefix in their key and are simply
no longer hit. The full mechanics are on [Cache Migration (0.2.x → 0.3.0)](../operations/cache-migration.md).

## The live-gated BifrostIntegrationTest

`BifrostIntegrationTest` is the suite's only live test: it talks to a real gateway and is skipped
unless **both** `BIFROST_API_KEY` and `BIFROST_URL` are set in the environment
(`@EnabledIfEnvironmentVariable` on each, `.+`), so ordinary `mvn verify` runs skip it silently.

The test class works against a `@TempDir` cache directory with a `LOCAL`/`ERROR` cache manager and
reads credentials from a `SystemEnvironment`. Its five tests:

1. **`chat`** — one tiny request (`openai/gpt-4o-mini`, "Reply with OK") must return a non-blank
   answer.
2. **`embedding`** — one embedding request (`openai/text-embedding-3-small`) must return a
   non-empty vector and land in the file `Embedding_text-embedding-3-small.json` — the stripped
   name, visible proof of the cache-identity rule.
3. **`chatHitsNativeCacheEntry`** — seeds a sentinel answer (`SENTINEL-FROM-NATIVE-OPENAI-CACHE`)
   under the **native** `OPENAI` `gpt-4o-mini` identity (built from an `OPENAI` configuration whose
   seed and temperature the Bifrost configuration copies; no OpenAI key is needed and OpenAI is
   never called), flushes, drops the in-memory local caches with
   `ClearLocalCachesExtension.clearInstances()`, then serves the same prompt through the Bifrost
   provider from a reloaded cache manager. The assertion is the sentinel itself: the Bifrost model
   must be answered **from the cache without any request**.
4. **`embeddingHitsNativeCacheEntry`** — the same idea for embeddings: a sentinel `float[]` is put
   into a cache named `text-embedding-3-small` (the native identity), and the Bifrost creator for
   `openai/text-embedding-3-small` must return exactly that vector, cache-only.
5. **`toolLoopIsReplayedFromCache`** — runs a LangChain4j `AiServices` tool loop over Bifrost once
   (a `@Tool` method returning a secret number; a `CountingChatModel` asserts at least two model
   calls and that the tool executed), flushes, drops the local caches, and then **replays the whole
   loop** with a delegate that throws `AssertionError` if it is ever reached — the replayed answer
   must equal the live one. This pins that `CachingChatModel`'s tool-call caching (the key includes
   the tool specifications sorted by name and the stored reply keeps the tool-call ids) works
   end to end behind the Bifrost provider.

```mermaid
sequenceDiagram
    participant Test as BifrostIntegrationTest
    participant Seed as Seeding CacheManager
    participant Disk as @TempDir cache files
    participant Live as Live CacheManager
    participant BF as Bifrost ChatModel
    Test->>Seed: put SENTINEL under OPENAI gpt-4o-mini identity
    Seed->>Disk: flush
    Test->>Test: ClearLocalCachesExtension.clearInstances()
    Test->>Live: new CacheManager over the same temp dir
    Test->>BF: chat("Reply with OK") through CachingChatModel
    BF->>Live: cache.get (stripped identity)
    Live->>Disk: read the seeded entry
    Live-->>BF: SENTINEL
    BF-->>Test: SENTINEL (no request to any model)
```

*The cache-hit tests seed the native-platform identity, reload the manager from disk, and assert
that Bifrost is answered from that entry without contacting any model — the shared cache identity
proven end to end.*

### CI workflow: bifrost.yml

The test runs in its own GitHub Actions workflow, [`.github/workflows/bifrost.yml`](../../.github/workflows/bifrost.yml),
rather than in the shared verify workflow, because it needs repository secrets:

- **Triggers:** pushes to `main` (ignoring `v*` tags, with `paths-ignore` for `docs/**` and
  `openwiki/**`), pull requests (opened/synchronize/reopened, same path filter), and manual
  `workflow_dispatch`.
- **Gating:** the job-level `if` is
  `github.event.pull_request.head.repo.fork != true && github.actor != 'dependabot[bot]'` —
  secrets are unavailable to fork PRs and to Dependabot, so there would be nothing to test
  against. (The Dependabot check is a legacy holdover; dependency PRs now come from Renovate,
  whose same-repository branches are not forks and still run the job.)
- **Environment:** the job exports `BIFROST_API_KEY: ${{ secrets.BIFROST_API_KEY }}` and
  `BIFROST_URL: ${{ secrets.BIFROST_URL }}` — exactly the two variables the test's
  `@EnabledIfEnvironmentVariable` annotations require, so the suite is enabled there even though
  it would skip on a developer machine.
- **Steps:** checkout with submodules; a "Determine Java version" step that evaluates
  `maven.compiler.target` → `maven.compiler.release` → `java.version` from the POM via
  `mvn help:evaluate` (stripping a leading `1.`, failing with a `::error` if none resolves) and
  installs that temurin JDK; Maven 3.9.16 (the same version the shared ardoco Maven workflow
  uses); then
  `mvn -U -B -Dtest=BifrostIntegrationTest -Dsurefire.failIfNoSpecifiedTests=false test`
  (`failIfNoSpecifiedTests=false` keeps the run green if the class is somehow filtered out).

## Focused tests at a glance

| Test class | What it pins |
| --- | --- |
| `BifrostTest` (util) | `BIFROST_URL` returned when set and required (`IllegalStateException`) otherwise; `BIFROST_API_KEY` required; `headers("k")` = `Map.of("x-bf-vk", "k")`; `cacheModelName` strips up to the first `/`, keeps nested names, leaves unprefixed names unchanged, rejects `openai/`. All hermetic over `MapEnvironment`. |
| `ChatModelProviderTest` | `bifrostCacheParametersIgnoreProviderPrefix` (Bifrost and OpenAI providers with `openai/gpt-4o-mini` / `gpt-4o-mini` have equal `cacheParameters()` while `modelName()` keeps the prefix), `openWebUiCacheParametersKeepName`, `buildsBifrostModel`, `bifrostRequiresKeyAndUrl`. |
| `CachedEmbeddingCreatorTest` | `createBuildsBifrostCreator` (both variables required, else `create` fails fast) and `bifrostCreatorSharesCacheWithOpenAi` (a vector stored under the native name is served to the Bifrost creator with zero model calls). |
| `EmbeddingRetryTest` | Transient-error/retry policy driven through the Bifrost creator against a local HTTP stub (429/503 retried byte-identically, persistent 429 keeps its cause, context-length 400 truncates). |
| `BifrostIntegrationTest` | Live gateway: chat + embedding smoke, native-identity cache hits without requests, and the `AiServices` tool-loop replay. |

Hermetic commands:

```sh
mvn -q test -Dtest=BifrostTest,ChatModelProviderTest,CachedEmbeddingCreatorTest,EmbeddingRetryTest
BIFROST_API_KEY=... BIFROST_URL=... mvn -q test -Dtest=BifrostIntegrationTest   # requires a live gateway
```

## Where to read next

- [Chat Models](../chat/chat-models.md) — the platform table, `LazyChatModel`, and where the
  Bifrost branch sits among the platforms.
- [Embeddings](../embeddings/embeddings.md) — `CachedEmbeddingCreator`'s execution path, thread
  counts, and the retry policy the Bifrost creator participates in.
- [Cache Keys](../cache/cache-keys.md) — the key types and file naming that `cacheModelName` feeds.
- [Environment and Configuration](../concepts/environment-provider.md) — the seam `Bifrost` reads
  through, and the full environment-variable reference.
- [Cache Migration (0.2.x → 0.3.0)](../operations/cache-migration.md) — the migration script for
  existing cache directories.
- [Operations and Deployment](../operations/deployment.md) — the CI workflow family
  `bifrost.yml` belongs to.
- [Testing Strategy](../testing/strategy.md) — how the live-gated test fits the hermetic suite.
