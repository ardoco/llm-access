---
type: Architecture
title: Architecture Overview
description: System map of the llm-access library — the chat, embedding, and cache subsystems plus the util layer, their dependency direction, the public API surface, and the cross-cutting no-global-environment invariant.
tags: [architecture, overview, subsystems, dependency-direction, caching]
openwiki:
  roles: [architecture, repository]
  change_kinds: [public-api, lifecycle]
  source_paths:
    - README.md
    - pom.xml
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelProvider.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/LlmConfiguration.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/CachingChatModel.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/EmbeddingCreator.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreator.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/Cache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisCache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/util/EnvironmentProvider.java
  symbols: [ChatModelProvider, LlmConfiguration, LazyChatModel, CachingChatModel, EmbeddingCreator, EmbeddingCreator.create, CachedEmbeddingCreator, CacheManager, CacheManager.getDefaultInstance, Cache, ChatCacheParameter, EnvironmentProvider, SystemEnvironment, MapEnvironment, NoGlobalEnvironmentTest]
  test_paths:
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/ArchitectureTest.java
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/util/NoGlobalEnvironmentTest.java
  invariants:
    - Chat and embedding build on the cache subsystem; the cache subsystem reads its settings from an injected EnvironmentProvider; nothing depends on application-specific configuration objects.
    - Model name, seed, and temperature are part of chat cache identity, so runs with a fixed seed and temperature are reproducible from cache.
    - No static EnvironmentProvider fields; CacheManager.getDefaultInstance is callable only from EmbeddingCreator.create(EmbeddingConfiguration).
    - createChatModel fails fast on missing credentials but constructs the platform client lazily via LazyChatModel.
  validation_commands: ["mvn verify"]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T18:21:15.831Z
sources:
  - id: openwiki-source-2355f81d7cf522f8dbdaabd4
    resource: repo://pom.xml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-4fd2e823addcf84d995a9216
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
  - id: openwiki-source-ba0dc6c01c930c4c675be60f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheKey.java
  - id: openwiki-source-afc251b7258caad3fb7240df
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheParameter.java
  - id: openwiki-source-277faa567866b847ad915298
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/embedding/EmbeddingCacheKey.java
  - id: openwiki-source-0e1a34dfb56fd22da704bad5
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/embedding/EmbeddingCacheParameter.java
  - id: openwiki-source-1f5a15e9c371ebda0b1a11b5
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LocalCache.java
  - id: openwiki-source-3271c6eda3989c506bd0f1f0
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisAdapter.java
  - id: openwiki-source-9c0be2a8e438a2a14ff8210b
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisCache.java
  - id: openwiki-source-1b5f9de2685a5c30b15a20e4
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisAdapter.java
  - id: openwiki-source-406400bb0fa6384c6e01eaf2
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisCache.java
  - id: openwiki-source-40c4513abd4e4ec4b3783b4a
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/UnifiedRedisClient.java
  - id: openwiki-source-85b58b8b1c96d35aae37196c
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/CachingChatModel.java
  - id: openwiki-source-cc5a2b50d20e43f17b5eed14
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelProvider.java
  - id: openwiki-source-0b4677f8f39dc9e8c379789c
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelUtils.java
  - id: openwiki-source-ce0c57060f690ee62c7b08e1
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/LazyChatModel.java
  - id: openwiki-source-fac3ed967ea0ee2556a0e7eb
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/LlmConfiguration.java
  - id: openwiki-source-acfc0031619891f89bff6e82
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/BifrostEmbeddingCreator.java
  - id: openwiki-source-99c1b1a119adf90d8c3c650f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreator.java
  - id: openwiki-source-d750b4fe48944bf1f4e1e0d7
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/EmbeddingConfiguration.java
  - id: openwiki-source-486d6dcc76cb591ebe94a40f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/EmbeddingCreator.java
  - id: openwiki-source-759134602950914f8bf8af08
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/MockEmbeddingCreator.java
  - id: openwiki-source-5f9d0ad23499c0aa6d16c821
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/OllamaEmbeddingCreator.java
  - id: openwiki-source-a9b634bfabae5b8a6f5fb15e
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/OnnxEmbeddingCreator.java
  - id: openwiki-source-bbadcb97ac85a13457f94d29
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/OpenAiEmbeddingCreator.java
  - id: openwiki-source-4cb1f7f9ff22fa760910f687
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/OpenWebUiEmbeddingCreator.java
  - id: openwiki-source-74ec3f5f99ed6a20eea5c444
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/util/Bifrost.java
  - id: openwiki-source-f933314cddd3af5c44148dcf
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/util/EnvironmentProvider.java
  - id: openwiki-source-4feeab6332f6627178c60394
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/ArchitectureTest.java
  - id: openwiki-source-4b6b4f64ed3940f2c842548e
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelProviderTest.java
  - id: openwiki-source-8508eb6fd9c6f6d2c451351a
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/embedding/EmbeddingRetryTest.java
  - id: openwiki-source-6657b8392fc18b157b18e55c
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/util/NoGlobalEnvironmentTest.java
generated: { by: "openwiki/0.9.0", at: "2026-11-30T18:21:15.831Z" }
---

# Architecture Overview

`llm-access` (`io.github.ardoco:llm-access`, version `0.3.2-SNAPSHOT`, built on the released
`io.github.ardoco:parent` `2.2.0`) is a reusable Java 21 library for talking to LLMs and
embedding models through [LangChain4j](https://docs.langchain4j.dev/), with a pluggable caching
layer around both. The code is organized into four subsystems whose dependency direction is
one-way: the **chat** and **embedding** subsystems build on the **cache** subsystem, and the cache
subsystem reads its configuration from the **util** layer. [Quickstart](../quickstart.md) routes
change areas to the dedicated pages; this page is the map of how the parts fit together.

## Subsystems and dependency direction

| Subsystem | Package(s) | Core types | Depends on |
| --- | --- | --- | --- |
| util | `...llm.util` | `EnvironmentProvider`, `SystemEnvironment`, `MapEnvironment`, `Bifrost`, `KeyGenerator`, `Futures` | nothing internal (dotenv-java, slf4j) |
| cache | `...llm.cache` (+ `cache.chat`, `cache.embedding`) | `Cache`, `CacheKey`, `CacheParameter`, `CacheType`, `CacheManager`, `HierarchicalCache`, `LocalCache`, `RedisCache`, `RestRedisCache`, `UnifiedRedisClient`, `RedisAdapter`, `RestRedisAdapter` | util (`EnvironmentProvider`) |
| chat | `...llm.chat` | `ChatModelProvider`, `LlmConfiguration`, `ChatModelPlatform`, `LazyChatModel`, `CachingChatModel`, `ChatModelUtils` | cache (typed chat keys and parameters), util |
| embedding | `...llm.embedding` | `EmbeddingCreator`, `EmbeddingConfiguration`, `EmbeddingPlatform`, `CachedEmbeddingCreator` and platform creators | cache (`CacheManager`), util |

Two rules hold across the whole map:

1. **Dependencies point toward the cache, and from the cache toward util.** `ChatModelProvider`
   exposes its model settings as a `ChatCacheParameter` (`cacheParameters()`), and
   `CachingChatModel`/`ChatModelUtils` are written against `Cache<ChatCacheKey>`; every real
   embedding creator receives a `CacheManager` and stores embeddings in a
   `Cache<EmbeddingCacheKey>` obtained from it. The cache backends in turn read connection settings
   from the `EnvironmentProvider` the manager carries — `REDIS_URL` for direct Redis,
   `REST_REDIS_URI` (plus optional `REST_REDIS_USERNAME`/`REST_REDIS_PASSWORD`) for REST-Redis —
   and both Redis flavors operate through the `UnifiedRedisClient` seam: `RedisCache` talks to a
   `RedisAdapter` over a Jedis client, while `RestRedisCache` (a subclass of `RedisCache`) talks to
   a `RestRedisAdapter` over the org.fuchss rest-redis client. The util layer depends on nothing
   internal; it is the base of the stack.
2. **Nothing depends on an application-specific configuration object.** Model settings travel as
   the framework-neutral records `LlmConfiguration` and `EmbeddingConfiguration` (plus, for
   caching, a `CacheManager`). Platform endpoints are either read from the environment
   (`OLLAMA_HOST`, `OPENWEBUI_URL`) or hardcoded per platform
   (`https://api.helmholtz-blablador.fz-juelich.de/v1` for Blablador,
   `https://api.deepseek.com/v1` for DeepSeek) inside `ChatModelProvider`; the Bifrost gateway's
   URL and virtual key come from the util-layer `Bifrost` helper (`BIFROST_URL`,
   `BIFROST_API_KEY`). This neutrality is the deliberate replacement for the coupling LiSSA
   originally required, and it is what lets LiSSA, ardoco, and other tools share one
   implementation.

## Subsystem flow

```mermaid
flowchart TD
    APP["application code"]

    subgraph UTIL["util layer"]
        ENV["EnvironmentProvider"]
        SYS["SystemEnvironment"]
        MAP["MapEnvironment"]
        SYS --> ENV
        MAP --> ENV
    end

    subgraph CFG["configuration records"]
        LLM["LlmConfiguration"]
        EMB["EmbeddingConfiguration"]
    end

    subgraph CHATSYS["chat subsystem"]
        PROV["ChatModelProvider"]
        LAZY["LazyChatModel"]
        CCM["CachingChatModel"]
    end

    subgraph EMBEDSYS["embedding subsystem"]
        FACT["EmbeddingCreator.create"]
        CEC["CachedEmbeddingCreator"]
    end

    subgraph CACHESYS["cache subsystem"]
        MGR["CacheManager"]
        HIER["HierarchicalCache"]
        LOCAL["LocalCache"]
        RC["RedisCache"]
        RRC["RestRedisCache"]
        URI["UnifiedRedisClient"]
        RJA["RedisAdapter"]
        RRA["RestRedisAdapter"]
    end

    APP --> LLM
    APP --> EMB
    APP -- "creates or configures" --> MGR

    LLM -- "configures" --> PROV
    EMB -- "configures" --> FACT

    LLM -- "carries" --> ENV
    EMB -- "carries" --> ENV

    PROV -- "returns" --> LAZY
    LAZY -- "wrapped by" --> CCM
    FACT -- "returns" --> CEC

    CCM -- "receives cache from" --> MGR
    CEC -- "obtains cache from" --> MGR

    MGR -- "creates" --> LOCAL
    MGR -- "creates" --> RC
    MGR -- "creates" --> RRC
    MGR -- "folds into" --> HIER

    RC -- "reads REDIS_URL from" --> ENV
    RRC -- "reads REST_REDIS_URI from" --> ENV

    RC -- "operates through" --> RJA
    RRC -- "operates through" --> RRA
    RJA -- "implements" --> URI
    RRA -- "implements" --> URI
```

*Configuration records carry an `EnvironmentProvider`; providers and creators build the LangChain4j
models. The application obtains the chat `Cache` from a `CacheManager` and passes it into
`CachingChatModel`, while `CachedEmbeddingCreator` fetches its `Cache` from the `CacheManager` it is
given; the manager creates the concrete backends (folding multiple ones into `HierarchicalCache`).
Both Redis backends operate through `UnifiedRedisClient` adapters — `RedisAdapter` over Jedis for
`RedisCache`, `RestRedisAdapter` over the org.fuchss rest-redis client for `RestRedisCache` — and
read their connection settings from the manager's environment.*

## Public API surface

The library's entry points are deliberately small:

- **Chat** — build an `LlmConfiguration` (`of(platform, modelName)` or the builder; defaults
  `DEFAULT_SEED = 133742243`, `DEFAULT_TEMPERATURE = 0.0`), then
  `new ChatModelProvider(config).createChatModel()` for platforms `OPENAI`, `OLLAMA`,
  `BLABLADOR`, `DEEPSEEK`, `OPENWEBUI`, or `BIFROST`. `createChatModel()` fails fast on missing
  credentials but constructs the platform client lazily via `LazyChatModel`. Wrap the result in
  `new CachingChatModel(model, cache)` for transparent caching, or use `ChatModelUtils` for
  single (`cachedRequest`) and n-fold (`nCachedRequest`) requests. `provider.cacheParameters()`
  yields the `ChatCacheParameter` used to obtain a matching cache from a `CacheManager`
  (see [Chat Models](../chat/chat-models.md) and
  [Cached Chat Requests](../chat/cached-chat.md)).
- **Embeddings** — build an `EmbeddingConfiguration` (`of(platform, modelName)` or
  `onnx(model, pathToModel, pathToTokenizer)`), then
  `EmbeddingCreator.create(configuration[, cacheManager])` for platforms `OLLAMA`, `OPENAI`,
  `ONNX`, `OPENWEBUI`, `BIFROST`, or `MOCK` (see [Embeddings](../embeddings/embeddings.md)).
- **Cache** — either `CacheManager.setCacheDir(dir[, environment])` followed by
  `CacheManager.getDefaultInstance()`, or a standalone `new CacheManager(path[, environment])`.
  `getCache(parameters)` hands out memoized `Cache` instances whose names combine the mode prefix
  (`Chat`/`Embedding`) with the parameters — never the calling class; `flush()` persists all of
  them (see [Cache Hierarchy and Manager](../cache/cache-hierarchy.md) and
  [Cache Core](../cache/cache-core.md)). The package-private `resetDefaultInstance()` exists purely
  for test isolation (it flushes and clears the default instance so tests start clean); library
  consumers still rely on `setCacheDir`/`getDefaultInstance`.
- **Environment** — an `EnvironmentProvider` implementation passed to the configurations and the
  manager: `SystemEnvironment` (system variables with a lazy `.env` fallback) or `MapEnvironment`
  (immutable in-memory map for tests and programmatic setups)
  (see [Environment and Configuration](../concepts/environment-provider.md)).

## Reproducibility: why seed and temperature live in the cache key

Caching is the intended way to use this library, and it works because cache identity includes
everything that makes a model answer deterministic. A chat cache key carries the model name, the
seed, the temperature, the `CHAT` mode, and the request content; the chat cache file is
`Chat_<model>_<seed>[_<temperature>].json`, with the temperature component omitted when it is
`0.0`. With a fixed seed and temperature, identical requests therefore map to the same entry and
are served from cache instead of being re-sent to the model — cutting API cost and latency and
making runs reproducible. Embedding keys pin seed and temperature to −1 (embeddings are
deterministic) and use the `EMBEDDING` mode, so chat and embedding entries never collide and
different models, seeds, and temperatures stay apart automatically
(see [Cache Keys](../cache/cache-keys.md)).

Two mechanics make this practical:

- `CachingChatModel` funnels every `ChatModel` overload through `doChat`, returns stored responses
  on a hit without contacting the delegate, and flushes immediately after each newly computed
  response so file-backed caches persist incrementally. Requests with tool specifications are
  keyed by the messages plus the tool specifications sorted by name, and the cached
  `CachedAiMessage` replays the tool calls with their ids so a tool loop can be resumed from the
  cache (see [Cached Chat Requests](../chat/cached-chat.md)).
- `CachedEmbeddingCreator` caches each embedding under a content-derived key, parallelizes batches
  (per-platform thread counts; OpenAI and Bifrost use 40, Ollama, ONNX, and Open WebUI use 1), and
  recovers from over-long inputs by jtokkit-driven truncation to `MAX_TOKEN_LENGTH` (8000), cached
  under a separate `_fixed_` key.

The `LOCAL` backend is what makes the results portable: its files are self-contained, and their
naming (temperature omitted when `0.0`) and embedding key formats are kept backward-compatible with
LiSSA's existing caches. Local caches are shared per file, not per manager: `LocalCache.forFile`
hands the same instance to every caller of the same normalized file path, whatever `CacheManager`
asked for it, and a JVM shutdown hook writes the pending entries of all local caches (an explicit
`flush()` at the end of a run is still recommended). A cache directory therefore doubles as an
offline **replication package** — layer `LOCAL` underneath `REDIS`/`REST_REDIS` while
experimenting, flush at the end, ship the directory, and replicators re-run with
`CACHE_HIERARCHY=LOCAL` and no model access
(see [Operations and Deployment](../operations/deployment.md)).

## The no-global-environment invariant

Environments are values, not singletons: an `EnvironmentProvider` is always passed as a
constructor argument or held in an instance field, and the library uses the `CacheManager` it is
given instead of falling back to a global instance. This is enforced, not merely convention, by
two ArchUnit rules in `NoGlobalEnvironmentTest` (which analyzes all non-test classes under
`edu.kit.kastel.mcse.ardoco.llm`):

1. **`noStaticEnvironmentFields`** — no static field may have a type assignable to
   `EnvironmentProvider` ("environments must be injected, not shared globally").
2. **`defaultCacheManagerOnlyInConvenienceOverload`** — `CacheManager.getDefaultInstance()` may
   only be called from `EmbeddingCreator.create(EmbeddingConfiguration)`; everywhere else the
   cache manager — and with it the cache environment — must be injected.

The one sanctioned call site is the convenience overload
`EmbeddingCreator.create(configuration)`, which delegates to
`create(configuration, CacheManager.getDefaultInstance())` and returns a `MockEmbeddingCreator`
before touching the manager when the platform is `MOCK`, so a mock creator can be built without
any cache setup. Creating an environment-less `LlmConfiguration`, `EmbeddingConfiguration`, or
`CacheManager` is not a violation: their builders and constructors default to a **new**
`SystemEnvironment` instance per object (system variables plus `.env`), never to a shared static
one (see [Environment and Configuration](../concepts/environment-provider.md)).

## Cache-identity completeness, also enforced by ArchUnit

The no-global-environment rules are not the only ArchUnit guard. `ArchitectureTest` enforces the
completeness of cache identity structurally: every `CacheKey` implementation must have a static
`of(CacheParameter, String)` factory that reads every attribute of its `CacheParameter`, and every
`CacheParameter` implementation must have a `parameters()` method that accesses all of its fields.
Both rules exist because a configuration attribute missing from the key or from the cache file
name would make different model configurations share cache entries or cache files — silently
returning wrong cached results — so the completeness that the reproducibility guarantee relies on
cannot regress unnoticed (see [Cache Keys](../cache/cache-keys.md) and
[Testing Strategy](../testing/strategy.md)).

## Toolchain

- **Build**: Java 21 on the released `io.github.ardoco:parent` `2.2.0` parent POM; the artifact is
  `io.github.ardoco:llm-access` (`0.3.2-SNAPSHOT`). CI runs `mvn verify` via the shared ardoco
  workflow; `mvn spotless:apply` gates formatting.
- **Model access**: LangChain4j `1.23.0` imported as a BOM — `langchain4j-core`, `langchain4j`,
  `langchain4j-embeddings`, `langchain4j-ollama`, and `langchain4j-open-ai` (used for OpenAI,
  Blablador, DeepSeek, Open WebUI, and Bifrost endpoints).
- **Caching support**: `jtokkit` `1.1.0` (token counting for the long-text fallback),
  `org.fuchss:rest-redis` `0.1.7` (REST-Redis client), Jackson (cache serialization).
- **Environment**: `dotenv-java` `3.2.0` (the `.env` support inside `SystemEnvironment`), slf4j
  for logging.
- **Testing**: Testcontainers (`2.0.5` BOM, test scope) for the Docker-gated REST-Redis
  integration test, plus ArchUnit `1.5.1` for the architecture rules above
  (see [Testing Strategy](../testing/strategy.md)).
- **Release plumbing**: `flatten-maven-plugin` is pinned to `1.9.0` because the ardoco parent
  references the plugin without a version and `1.8.0` has an NPE regression in its CI-friendly
  interpolator. The `central-publishing-maven-plugin` overrides the parent's `deploymentName` to
  `ardoco-llm-access` (with `autoPublish` and `waitUntil published`) so the bundle is named
  distinctly in the Central Publisher Portal.

## Where to read next

- [Chat Models](../chat/chat-models.md) and [Cached Chat Requests](../chat/cached-chat.md) — the chat subsystem in detail.
- [Embeddings](../embeddings/embeddings.md) — the embedding creators, parallelism, and long-text recovery.
- [Cache Core](../cache/cache-core.md), [Cache Keys](../cache/cache-keys.md),
  [Cache Hierarchy and Manager](../cache/cache-hierarchy.md), and
  [Cache Backends](../cache/cache-backends.md) — the caching stack.
- [Environment and Configuration](../concepts/environment-provider.md) — where credentials, hosts, and cache settings come from.
- [Operations and Deployment](../operations/deployment.md) — running the backends and replication packages.
- [Testing Strategy](../testing/strategy.md) — hermetic tests, Docker gating, and the ArchUnit rules.
