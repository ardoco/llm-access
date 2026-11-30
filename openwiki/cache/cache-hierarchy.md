---
type: Architecture
title: Cache Hierarchy and Manager
description: CacheManager owns the default cache manager, names caches after the parameters' cache mode (Chat_/Embedding_) plus the parameter identifier, and builds the HierarchicalCache layering over the cache backends; CacheReplacementStrategy resolves conflicts between layers with write-through semantics and backfill.
tags: [cache, architecture, workflow]
openwiki:
  roles: [architecture, operations, workflow]
  change_kinds: [lifecycle, public-api]
  source_paths:
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheParameter.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LargeLanguageModelCacheMode.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/HierarchicalCache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheReplacementStrategy.java
  symbols: [CacheManager, CacheManager.setCacheDir, CacheManager.getDefaultInstance, CacheManager.resetDefaultInstance, CacheManager.getCache, CacheManager.buildCacheHierarchy, CacheManager.flush, CacheParameter, CacheParameter.mode, LargeLanguageModelCacheMode, LargeLanguageModelCacheMode.cacheNamePrefix, HierarchicalCache, CacheReplacementStrategy, CacheReplacementStrategy.resolve, CacheReplacementStrategy.resolveViaInternalKey]
  test_paths:
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManagerTest.java
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/HierarchicalCacheTest.java
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheReplacementStrategyTest.java
  invariants:
    - getDefaultInstance throws IllegalStateException until setCacheDir has been called.
    - setCacheDir and the no-environment constructors fall back to a new SystemEnvironment.
    - Hierarchy and replacement strategy are read at construction; Redis connection settings are read when a cache is first requested.
    - Cache names are the mode's cacheNamePrefix (Chat/Embedding) plus parameters(), independent of the caller; chat and embedding caches never share a file.
    - getCache memoizes by name and throws IllegalArgumentException when the same name is requested with parameters that are not equal.
    - Colons in cache names are replaced with double underscores and forward or backward slashes with double hyphens before use as file names.
    - LocalCache instances are shared per file path across managers (the LocalCache.forFile registry); conflicting parameters for one file are rejected.
    - HierarchicalCache.put writes through to all layers; get reads all layers and backfills missing ones; flush cascades to every layer.
    - Base resolve backfills either direction (returning the present value) and otherwise returns the primary value; ERROR throws IllegalStateException on deepEquals-mismatched non-null values; OVERWRITE overwrites the secondary with the primary and returns the primary value.
  validation_commands: ["mvn -q test -Dtest=CacheManagerTest,HierarchicalCacheTest,CacheReplacementStrategyTest"]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T18:21:15.831Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-824a85d7be154153c14cda51
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/Cache.java
  - id: openwiki-source-4fd2e823addcf84d995a9216
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
  - id: openwiki-source-9a928fd3a5261773953a3859
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheReplacementStrategy.java
  - id: openwiki-source-afc251b7258caad3fb7240df
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheParameter.java
  - id: openwiki-source-0e1a34dfb56fd22da704bad5
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/embedding/EmbeddingCacheParameter.java
  - id: openwiki-source-9254ad363ba331094d066d08
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/HierarchicalCache.java
  - id: openwiki-source-acabfe13463ce32bcd989af3
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LargeLanguageModelCacheMode.java
  - id: openwiki-source-1f5a15e9c371ebda0b1a11b5
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LocalCache.java
  - id: openwiki-source-9c0be2a8e438a2a14ff8210b
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisCache.java
  - id: openwiki-source-406400bb0fa6384c6e01eaf2
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisCache.java
  - id: openwiki-source-85b58b8b1c96d35aae37196c
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/CachingChatModel.java
  - id: openwiki-source-cc5a2b50d20e43f17b5eed14
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/chat/ChatModelProvider.java
  - id: openwiki-source-acfc0031619891f89bff6e82
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/BifrostEmbeddingCreator.java
  - id: openwiki-source-99c1b1a119adf90d8c3c650f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreator.java
  - id: openwiki-source-486d6dcc76cb591ebe94a40f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/EmbeddingCreator.java
  - id: openwiki-source-30f99b58023b3a9a8c01b6d4
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManagerTest.java
  - id: openwiki-source-1723ede8db0a8d28f9bd768f
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheReplacementStrategyTest.java
  - id: openwiki-source-9f073181959c4e22c4336039
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/chat/CachingChatModelTest.java
  - id: openwiki-source-4a135d2165a0a7ee830a83c2
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreatorTest.java
generated: { by: "openwiki/0.9.0", at: "2026-11-30T18:21:15.831Z" }
---

# Cache Hierarchy and Manager

`CacheManager` is the entry point for obtaining caches. It owns the default singleton, derives cache
names from the requesting [CacheParameter](cache-core.md) — the cache mode's name prefix plus the
parameter identifier, never the calling class — and builds a [HierarchicalCache](#hierarchicalcache)
that stacks the [backends](cache-backends.md) primary-first over the
[storage abstractions](cache-core.md). `CacheReplacementStrategy` decides what happens when two layers
hold different values for the same key. Chat and embedding model code obtain their caches here (see
[Cache Keys](cache-keys.md) for the concrete key types and
[Architecture Overview](../architecture/overview.md) for where the cache subsystem sits).

## CacheManager lifecycle

- `CacheManager.setCacheDir(String)` — replaces the static default instance with a manager over the
  given directory (creating it if needed). Passing `null` uses `DEFAULT_CACHE_DIRECTORY = "cache"`.
  The single-argument variant reads the cache configuration and the Redis connection settings from a
  **new `SystemEnvironment()`**; the two-argument variant `setCacheDir(String, EnvironmentProvider)`
  takes an injected [environment](../concepts/environment-provider.md). Both are `static synchronized`
  and throw `IOException` when the directory cannot be created. Calling `setCacheDir` again installs a
  fresh manager whose cache memoization starts empty.
- `CacheManager.getDefaultInstance()` — returns the default instance, throwing `IllegalStateException`
  ("Cache directory not set") until `setCacheDir` has been called.
- `CacheManager.resetDefaultInstance()` — package-private, `static synchronized`: flushes the default
  instance if one exists, then clears it. Intended for testing only; after calling it, `setCacheDir`
  must be called again before `getDefaultInstance`.

The default instance lives in a `static volatile` field, and the manager itself is thread-safe: the
per-manager memoization map is guarded by synchronizing `getCache` and `flush` on the instance, and
the static lifecycle methods above are `static synchronized`.

The instance constructors come in three shapes:

- `CacheManager(Path cacheDir)` — reads configuration from a new `SystemEnvironment()`.
- `CacheManager(Path cacheDir, EnvironmentProvider environment)` — reads the replacement strategy and
  the hierarchy from the environment **at construction time**.
- `CacheManager(Path cacheDir, CacheReplacementStrategy replacementStrategy, List<CacheType> hierarchyConfig, EnvironmentProvider environment)`
  — explicit values, still requiring an environment because the Redis-based backends read their
  connection settings from it later.

All three funnel into the explicit constructor, which validates its inputs: it creates the directory
when it does not exist, throws `IllegalArgumentException` ("path is not a directory: …") when the path
exists but is not a directory, throws `IllegalArgumentException` when the hierarchy list is empty, and
`Objects.requireNonNull`s the strategy, hierarchy, and environment.

### Configuration timing

The hierarchy and the replacement strategy are read once at construction and kept in fields; they
never change for the lifetime of the manager. The Redis connection settings are read later:
`buildCacheHierarchy` instantiates the backends only when a cache is first requested via `getCache`,
and the Redis-backed constructors connect (and fail fast) at that point. A manager built with a
`REDIS` hierarchy therefore does not touch the network until the first `getCache` call —
`CacheManagerTest.passesEnvironmentToRedisCache` pins this down by asserting that the
`JedisConnectionException` names the `REDIS_URL` injected at construction.

## Configuration values

- `CACHE_HIERARCHY` (default `LOCAL`) — comma-separated `CacheType` values, **primary first**. Parsing
  removes single quotes, replaces double quotes with spaces, splits on commas, trims each entry, and
  maps it case-insensitively to the `CacheType` enum. Empty entries throw `IllegalArgumentException`
  ("Cache hierarchy contains empty cache type"); unknown values throw with the list of valid options.
- `CACHE_REPLACEMENT_STRATEGY` (default `NONE`) — one of `NONE`, `ERROR`, `OVERWRITE`, parsed via
  `valueOf` after trimming and upper-casing; invalid values throw `IllegalArgumentException` listing
  the valid options.

Both are read from the manager's `EnvironmentProvider`, so tests can inject a `MapEnvironment` and
applications a `.env`-backed `SystemEnvironment`.

## getCache: naming and memoization

`getCache(CacheParameter<K> parameters)` is designed for use by model implementations:

- The name is `parameters.mode().cacheNamePrefix() + "_" + parameters.parameters()` — the mode's
  prefix (`Chat` or `Embedding`, from `LargeLanguageModelCacheMode`) followed by the parameter
  identifier — so the name **does not depend on the caller**: everyone requesting the same
  configuration shares one cache, and a chat and an embedding parameter with the same identifier use
  separate caches and separate files. Passing `null` parameters throws `IllegalArgumentException`.
  `ChatCacheParameter.parameters()` joins model name and seed and omits the temperature when it is
  `0.0`; `EmbeddingCacheParameter.parameters()` is the bare model name (see
  [Cache Keys](cache-keys.md)).
- The name is sanitized before use as a file name: every colon becomes a double underscore (`:` →
  `__`) and every forward or backward slash becomes a double hyphen (`/` and `\` → `--`), so model
  names such as `a:b` and provider-prefixed names such as `openai/gpt-4o-mini` produce flat file names
  (`Chat_a__b_1.json`, `Chat_openai--gpt-4o-mini_1.json`) instead of path escapes or subdirectories —
  with round-trip reload checks in `CacheManagerTest.encodesPathSeparatorsInFileName`.
- The resulting `Cache` is **memoized by name** within the manager: a repeated request with parameters
  equal to the stored ones returns the same instance, while the same name requested with parameters
  that are **not** `equals` throws `IllegalArgumentException` ("Cache with name … already exists with
  different parameters"). The conflict is detected on the `CacheParameter` objects, not on the derived
  name — two identity-distinct parameter objects that yield the same identifier collide (see
  `CacheManagerTest.getCacheConflictsOnDifferentParameters`).

```mermaid
flowchart TD
    P["getCache(parameters)"] --> N1{"parameters null?"}
    N1 -- yes --> ERR1["throw IllegalArgumentException"]
    N1 -- no --> N2["name = mode prefix + underscore + parameters()"]
    N2 --> SAN["sanitize colons and slashes"]
    SAN --> MEM{"name already memoized?"}
    MEM -- "equal parameters" --> RET["return memoized cache"]
    MEM -- "different parameters" --> ERR2["throw IllegalArgumentException, cache name exists with different parameters"]
    MEM -- "not memoized" --> BH["buildCacheHierarchy(name, parameters)"]
    BH --> L1["one backend per configured CacheType via Cache.createByType"]
    L1 --> FOLD["fold layers left into HierarchicalCache"]
    FOLD --> STORE["memoize by name and return"]
```
*`getCache` derives and sanitizes the mode-prefixed name, serves the memoized instance, rejects parameter conflicts, or builds and memoizes the hierarchy once.*

`flush()` flushes every cache this manager has handed out (see [HierarchicalCache](#hierarchicalcache)
for the cascade into the layers).

## One LocalCache instance per file, shared across managers

`buildCacheHierarchy` routes the `LOCAL` layers of every hierarchy through `Cache.createByType` →
`LocalCache.forFile`, which keys a static registry (`INSTANCES`) by the normalized absolute
cache-file path: all callers asking for the same file — whatever `CacheManager` they belong to —
share **one** instance (this also registers a JVM shutdown hook that flushes every live instance; see
[Cache Backends](cache-backends.md)). Two managers on the same directory therefore hand out the same
(`assertSame`) cache object for the same parameters, and the parameter conflict is also detected
across managers: a second manager requesting the same file with parameters that are not `equals` to
the ones already bound to it throws `IllegalArgumentException` ("Cache file … already exists with
different parameters"). `CacheManagerTest.managersShareLocalCache` and
`managersRejectConflictingParameters` pin both behaviors — one cache directory is consistent in
memory as well as on disk.

## buildCacheHierarchy: stacking the layers

`buildCacheHierarchy(name, parameters)` creates one backend per configured `CacheType` via
`Cache.createByType` (see [Cache Core](cache-core.md)) and folds them left into `HierarchicalCache`
instances:

1. Every layer receives the cache-file path `<cacheDir>/<name>.json` (ignored by the Redis-based
   layers) and the manager's shared static `ObjectMapper` (`MAPPER`, built once with Jackson 2
   compatibility defaults).
2. `Cache.createByType` instantiates `LocalCache`, `RedisCache`, or `RestRedisCache` per type; the
   `LOCAL` case goes through `LocalCache.forFile` (see above).
3. The created caches are folded left: the first cache starts as the composite, and each next cache is
   layered over it via `new HierarchicalCache<>(parameters, compositeSoFar, next, strategy)`. The
   first type in `CACHE_HIERARCHY` is therefore the primary layer of the outermost composite.
4. A single-type hierarchy returns the backend directly, with no layering.

Deeper hierarchies nest: for types `[A, B, C]` the result is `((A,B),C)` — the composite of the
earlier layers becomes the primary of the next `HierarchicalCache`, so a read resolves the innermost
pair first and the outermost pair last.

## HierarchicalCache

`HierarchicalCache<K>` (package-private) implements `Cache<K>` by composing a `primaryCache` and a
`secondaryCache` plus the configured `CacheReplacementStrategy`; all four constructor arguments are
`Objects.requireNonNull`ed.

- **Write-through:** every `put` variant (`put(String, String)`, `put(String, T)`,
  `putViaInternalKey`) writes to the primary and then to the secondary layer.
- **Read:** `get` reads both layers and delegates to `CacheReplacementStrategy.resolve`, which
  backfills whichever layer is missing the value; `getViaInternalKey` mirrors this via
  `resolveViaInternalKey`.
- **Membership:** `containsKey` is true when either layer holds the key.
- **Flush:** `flush` flushes both layers, so `CacheManager.flush()` cascades to every layer of every
  memoized cache — the step performed before shipping a `LOCAL` cache directory as a replication
  package (see [Operations and Deployment](../operations/deployment.md)).
- **Synchronization:** the read/write paths (`get`, `getViaInternalKey`, all `put` variants) are
  `synchronized` on the instance, so one composite can be shared across threads. `containsKey` and
  `flush` are not synchronized; they only delegate to the layers, which synchronize their own state.

```mermaid
sequenceDiagram
    participant Caller
    participant Hier as HierarchicalCache
    participant Prim as Primary Cache
    participant Sec as Secondary Cache
    participant Strat as CacheReplacementStrategy
    Caller->>Hier: get(key, clazz)
    Hier->>Prim: get(key, clazz)
    Hier->>Sec: get(key, clazz)
    Hier->>Strat: resolve(key, primary, secondary)
    alt both null
        Strat-->>Hier: null
    else one null
        Strat->>Strat: backfill the missing layer
        Strat-->>Hier: present value
    else both present and equal
        Strat-->>Hier: primary value
    else both present and differ
        alt NONE
            Strat-->>Hier: primary (both unchanged)
        else ERROR
            Strat-->>Hier: throws IllegalStateException
        else OVERWRITE
            Strat->>Sec: put(key, primary)
            Strat-->>Hier: primary
        end
    end
    Hier-->>Caller: resolved value
```
*Layered read: both layers are queried, the strategy resolves the pair, and a value present in only one layer is backfilled into the other (in either direction).*

## CacheReplacementStrategy

A **conflict** exists only when both layers hold a non-null value for the same key and the values are
not `Objects.deepEquals`-equal — `deepEquals` is used so structurally equal values (such as
deserialized embeddings or other arrays) count as agreement, not conflict.

| Strategy | Conflict (both non-null, differ) | Backfill (exactly one side null) | Both null / equal |
| --- | --- | --- | --- |
| `NONE` (default) | Return the primary value; leave both layers unchanged | Copy the present value into the missing layer, return it | Return the primary value |
| `ERROR` | Log an error and throw `IllegalStateException` ("Cache inconsistency detected for key …") | Same backfill as `NONE` | Same as `NONE` |
| `OVERWRITE` | Log a warning, overwrite the secondary with the primary value, return the primary value | Same backfill as `NONE` | Same as `NONE` |

Precisely:

- The **base `resolve`** handles backfill and the no-conflict cases: when the primary is `null` and
  the secondary is not, the secondary value is written into the primary and returned; when the
  primary is present and the secondary is `null`, the primary value is written into the secondary and
  returned; otherwise (both present and equal, or both `null`) the primary value is returned.
  Backfill happens for **every** strategy — `ERROR` and `OVERWRITE` only override the conflict case
  and delegate the rest to the base implementation.
- **`ERROR`** throws `IllegalStateException` on a `deepEquals`-mismatched pair of non-null values
  (after logging the key and both values). It tolerates null-vs-non-null pairs and identical content.
- **`OVERWRITE`** resolves a conflict by writing the primary value into the secondary cache and
  returning the primary value, after logging a warning with the overwritten value.

`resolve` and the deprecated `resolveViaInternalKey` mirror each other for the string-key and
internal-key code paths: the base internal-key variant backfills via `putViaInternalKey`, and the
`ERROR`/`OVERWRITE` constants override both methods with the same conflict semantics. The
internal-key variants exist because layer resolution must copy and overwrite values between two
layered caches without access to the original content (see [Cache Core](cache-core.md)).

## Consumers

- **Embeddings:** `CachedEmbeddingCreator` obtains its cache in its constructor via
  `cacheManager.getCache(embeddingCacheParameter)`. The cache identity is the model name wrapped in an
  `EmbeddingCacheParameter`; a second constructor overload `(model, cacheModelName, threads, …)` lets
  the identity differ from the requested model name — `BifrostEmbeddingCreator` passes
  `Bifrost.cacheModelName(model)` so Bifrost embeddings share cache files and entries with the native
  platforms (pinned by `CachedEmbeddingCreatorTest.bifrostCreatorSharesCacheWithOpenAi`).
  `EmbeddingCreator.create(configuration)` wires `CacheManager.getDefaultInstance()` — the one
  sanctioned default-instance call site (see
  [Environment and Configuration](../concepts/environment-provider.md)) — while
  `create(configuration, cacheManager)` passes an explicit manager, and the `MOCK` platform needs no
  cache at all.
- **Chat:** the cache is injected rather than fetched. `CachingChatModel(delegate, cache)` and
  `ChatModelUtils.cachedRequest(...)`/`nCachedRequest(...)` take the `Cache<ChatCacheKey>` as an
  argument. The caller combines `ChatModelProvider.cacheParameters()` — a `ChatCacheParameter` over
  chat model name, seed, and temperature — with a manager:

  ```java
  Cache<ChatCacheKey> cache = CacheManager.getDefaultInstance().getCache(provider.cacheParameters());
  ChatModel model = new CachingChatModel(provider.createChatModel(), cache);
  ```

  For the `BIFROST` platform `cacheParameters()` strips the provider prefix from the model name
  (`Bifrost.cacheModelName`), so gateway models share entries with the native platforms while
  `modelName()` and the requests keep the prefix. `CachingChatModel` flushes the cache after every
  newly computed response so file-backed layers persist incrementally.

## Changing layering or strategy

- Backend selection and order live in the `CACHE_HIERARCHY` environment variable and its
  `CacheManager.parseCacheHierarchy` parsing; add a new `CacheType` constant and a matching case in
  `Cache.createByType` (see [Cache Backends](cache-backends.md)).
- Conflict semantics live in the `CacheReplacementStrategy` enum bodies: add a new constant that
  overrides `resolve`/`resolveViaInternalKey` for the conflict case and delegates the rest to the base
  implementation. Keep the backfill behavior identical unless you intend to change it — both `ERROR`
  and `OVERWRITE` rely on delegating backfill to the base `resolve`.

## Focused tests

- `CacheManagerTest` — singleton lifecycle (`defaultInstanceRequiresDirectory`), `getCache` null
  rejection (`getCacheRejectsNull`), memoization for equal parameter records (`getCacheIsMemoized`),
  the parameter-conflict `IllegalArgumentException` (`getCacheConflictsOnDifferentParameters`, using
  identity-unequal `ConstantParameter` objects with the same identifier), mode-based naming and file
  names (`cacheNamesFollowModeAndParameters`), mode separation of chat and embedding caches with the
  same identifier (`chatAndEmbeddingCachesAreSeparate`), reading migrated-style `Chat_`/`Embedding_`
  fixtures with a fresh manager (`readsMigratedStyleFiles`), file-name sanitization for colons,
  forward slashes (with no-subdirectory and round-trip reload checks), and backslashes
  (`sanitizesColonsInFileName`, `encodesPathSeparatorsInFileName`, `encodesBackslashesInFileName`),
  flush persistence (`flushPersists`), constructor validation (empty hierarchy, non-directory path;
  `constructorValidation`), environment-driven configuration with fallback to the defaults
  (`readsConfigurationFromInjectedEnvironment`), per-file `LocalCache` sharing across managers and the
  cross-manager parameter conflict (`managersShareLocalCache`, `managersRejectConflictingParameters`),
  and that the injected environment reaches the Redis cache (`passesEnvironmentToRedisCache`).
- `HierarchicalCacheTest` — mock-based layer synchronization: `put` writes to both layers,
  `containsKey` is true when either layer has the key and false when neither does, and `flush` flushes
  both. Conflict resolution is deliberately tested separately.
- `CacheReplacementStrategyTest` — real `LocalCache` instances for primary and secondary: `NONE`
  identical/conflicting/null-primary and deep-equal-object cases; `ERROR` throws on conflict but
  tolerates null-vs-non-null and identical objects; `OVERWRITE` overwrites on conflict, does not
  overwrite identical values, and backfills in both directions. Also covers the
  `resolveViaInternalKey` path.

Run them with:

```sh
mvn -q test -Dtest=CacheManagerTest,HierarchicalCacheTest,CacheReplacementStrategyTest
```
