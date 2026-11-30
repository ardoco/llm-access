---
type: Architecture
title: Cache Core
description: The Cache interface with its factory and JSON conversion, the CacheKey toJsonKey/localKey split, CacheParameter, CacheType, and LargeLanguageModelCacheMode — the storage abstractions all chat and embedding caching builds on.
tags: [cache, architecture]
openwiki:
  roles: [architecture, domain]
  change_kinds: [public-api]
  source_paths:
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/Cache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheKey.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheParameter.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheType.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LargeLanguageModelCacheMode.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheParameter.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/embedding/EmbeddingCacheParameter.java
  symbols: [Cache, Cache.createByType, Cache.convert, Cache.getViaInternalKey, Cache.putViaInternalKey, CacheKey, CacheKey.MAPPER, CacheKey.toJsonKey, CacheKey.localKey, CacheParameter, CacheParameter.mode, CacheType, LargeLanguageModelCacheMode, LargeLanguageModelCacheMode.cacheNamePrefix]
  test_paths:
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheTest.java
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheKeySerializationTest.java
    - src/test/resources/cache/test-local-cache-sample.json
  invariants:
    - Cache values are stored as JSON strings; on failed deserialization a String-typed value is returned raw (legacy unserialized entries), any other failure throws IllegalArgumentException.
    - Cache.createByType requires a cacheDir for LOCAL and an ObjectMapper for REDIS and REST_REDIS; the EnvironmentProvider is forwarded to the Redis-based backends for their connection settings.
    - CacheKey.toJsonKey serializes all fields except the @JsonIgnore localKey and is the Redis hash key; localKey is a deterministic content UUID used by LocalCache and log output.
    - CacheKey.MAPPER is a tools.jackson JsonMapper (builderWithJackson2Defaults, INDENT_OUTPUT); the @JsonIgnore on localKey comes from com.fasterxml jackson-annotations 2.x — both are direct pom dependencies.
    - LargeLanguageModelCacheMode separates CHAT from EMBEDDING, so serialized keys of the two domains never collide, and its cacheNamePrefix (Chat/Embedding) starts every cache and file name via CacheParameter.mode().
    - LocalCache.forFile shares one instance per normalized cache-file path; a different CacheParameter for the same file is rejected.
    - getViaInternalKey and putViaInternalKey are deprecated and reserved for the long-text embedding recovery path and layer conflict resolution.
  validation_commands: ["mvn -q test -Dtest=CacheTest", "mvn -q test -Dtest=CacheKeySerializationTest"]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T18:21:15.831Z
sources:
  - id: openwiki-source-2355f81d7cf522f8dbdaabd4
    resource: repo://pom.xml
  - id: openwiki-source-824a85d7be154153c14cda51
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/Cache.java
  - id: openwiki-source-855ff655bdf1ca8f941195ab
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheKey.java
  - id: openwiki-source-4fd2e823addcf84d995a9216
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
  - id: openwiki-source-7925c464ca7a6e2861843582
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheParameter.java
  - id: openwiki-source-9a928fd3a5261773953a3859
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheReplacementStrategy.java
  - id: openwiki-source-aa1879ad3a2fbd42460c7ead
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheType.java
  - id: openwiki-source-ba0dc6c01c930c4c675be60f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheKey.java
  - id: openwiki-source-277faa567866b847ad915298
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/embedding/EmbeddingCacheKey.java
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
  - id: openwiki-source-99c1b1a119adf90d8c3c650f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreator.java
  - id: openwiki-source-91e90e06abef694a92ea2a06
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/util/KeyGenerator.java
  - id: openwiki-source-9727109b59766f9bf3510846
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheKeySerializationTest.java
  - id: openwiki-source-80764162ff1e0089fe344077
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheTest.java
  - id: openwiki-source-bf8ab9bc4c233ef5bca4a282
    resource: repo://src/test/resources/cache/test-local-cache-sample.json
generated: { by: "openwiki/0.9.0", at: "2026-11-30T18:21:15.831Z" }
---

# Cache Core

The cache core defines the abstractions all backends and consumers share. Chat and embedding
caching are built on `Cache<K extends CacheKey>`; concrete backends are described in
[Cache Backends](cache-backends.md), layering and management in
[Cache Hierarchy and Manager](cache-hierarchy.md), and the concrete key types in
[Cache Keys](cache-keys.md).

## Cache

`Cache<K extends CacheKey>` is the storage contract. Values are always persisted as JSON strings,
and the interface keeps that true at every boundary:

- `<T> T get(String key, Class<T> clazz)` — look up by the caller-facing content string and
  deserialize; returns `null` when absent.
- `void put(String key, String value)` and `<T> void put(String key, T value)` — store; the
  object variant is serialized to JSON before storage.
- `boolean containsKey(String key)`, `void flush()`, `CacheParameter<K> getCacheParameter()`.
- `getViaInternalKey(K key, Class<T> clazz)` / `putViaInternalKey(K key, T value)` — **deprecated**
  (`forRemoval = false`, javadoc: "DO NOT USE UNLESS YOU KNOW WHAT YOU ARE DOING"). They take the
  internal `K` key directly instead of deriving it from content. Their only legitimate call sites
  are the long-text embedding recovery path (`CachedEmbeddingCreator.tryToFixWithLength`, which
  must address a truncated-prefix entry under a custom local key via the deprecated
  `EmbeddingCacheKey.ofRaw`) and layer conflict resolution (`HierarchicalCache` and
  `CacheReplacementStrategy.resolveViaInternalKey`, which must copy and overwrite values between
  two layered caches without access to the original content). Everything else must go through the
  content-string methods so the mode-separation and key-derivation invariants hold.
- `static <T> T convert(jsonData, clazz, mapper)` — the deserialize helper every backend routes
  reads through. `null` input returns `null`. If deserialization fails and the target type is
  `String`, the raw string is returned — this keeps legacy, unserialized cache entries (plain
  string values written before JSON-string storage) readable. Any other deserialization failure
  throws `IllegalArgumentException`.

Callers never handle `CacheKey` instances directly: the backends derive the physical key from the
content string via the `CacheParameter` on every `get`/`put`/`containsKey`. Only the deprecated
internal-key methods bypass that derivation.

`Cache.createByType(CacheType type, CacheParameter<K> parameters, @Nullable String cacheDir,
@Nullable ObjectMapper mapper, EnvironmentProvider environment)` is the factory that
`CacheManager.buildCacheHierarchy` uses to instantiate every layer (each hierarchy shares one
`ObjectMapper` and one cache-file path; the Redis-based layers ignore the file path):

- `LOCAL` requires a non-null `cacheDir` → `LocalCache.forFile(cacheDir, parameters)`; a missing
  directory throws `IllegalArgumentException`. `forFile` shares one instance per normalized file
  path, so asking twice for the same file returns the same cache, and a second request with
  different parameters throws `IllegalArgumentException`.
- `REDIS` and `REST_REDIS` require a non-null `mapper` → `RedisCache` / `RestRedisCache`, which
  receive the [Environment](../concepts/environment-provider.md) and read their connection
  settings from it in their constructors (`REDIS_URL` for `RedisCache`; `REST_REDIS_URI`,
  `REST_REDIS_USERNAME`, and `REST_REDIS_PASSWORD` for `RestRedisCache`). A missing mapper throws
  `IllegalArgumentException`. The Redis-based constructors fail fast with
  `IllegalStateException` when the ping to the configured endpoint fails.

## CacheKey

`CacheKey` identifies a cache entry. It exposes a shared static `MAPPER` and two addressing methods
that are deliberately kept apart:

- `toJsonKey()` — default method that serializes the whole key with `MAPPER`; a serialization
  failure throws `IllegalArgumentException`. This JSON string is the **Redis hash key**:
  `RedisCache` addresses entries by it. The concrete keys annotate `localKey` (field and getter)
  with `@JsonIgnore`, so the JSON key never contains it.
- `localKey()` — "the key used to address this entry in file-based caches and in log output". It
  is a deterministic UUID derived from the cached content only (`KeyGenerator.generateKey`:
  `nameUUIDFromBytes` over the CRLF-normalized UTF-8 content; `ChatCacheKey.of` and
  `EmbeddingCacheKey.of` both set it this way), so `LocalCache` maps identical content to the
  same entry within its file.

The serialization stack mixes the two Jackson generations deliberately: `CacheKey.MAPPER` is a
Jackson 3 `tools.jackson.databind.json.JsonMapper` built with
`JsonMapper.builderWithJackson2Defaults()` and `SerializationFeature.INDENT_OUTPUT` enabled,
while the `@JsonIgnore` that hides `localKey` from `toJsonKey()` comes from
`com.fasterxml.jackson.annotation` (Jackson annotations 2.x). After the Jackson 3 migration both
are direct dependencies in `pom.xml` (`tools.jackson.core:jackson-databind` and
`com.fasterxml.jackson.core:jackson-annotations`), so the annotations remain effective for the
new databind. Because the serialized byte form is the Redis address,
`CacheKeySerializationTest` pins the exact JSON of a chat and an embedding key — any change in
property order, escaping, or whitespace invalidates every existing Redis cache.

The split is deliberate. Redis-backed caches need an address that carries the full configuration
(mode, model, seed, temperature, content) so entries of different configurations cannot overwrite
each other in a shared store — that is `toJsonKey()`. File-based caches isolate configurations per
file (`parameters()`) and only need a stable, content-derived handle inside the file — that is
`localKey()`, which is also what log lines reference. The two keys address the same logical entry
from the two storage worlds; a `LocalCache` read goes through `localKey()`, a `RedisCache` read
through `toJsonKey()`.

Because `mode` (`CHAT` vs `EMBEDDING`) is a serialized field of every concrete key, the JSON keys
of a chat entry and an embedding entry never collide even for identical model and content; local
files are additionally separated per cache. See [Cache Keys](cache-keys.md) for the concrete
implementations.

## CacheParameter

`CacheParameter<K extends CacheKey>` describes what makes a cache unique and how keys are built:

- `String parameters()` — a unique string identifying the configuration (model/seed/temperature
  for chat, model name for embedding); it is the file-name component `CacheManager` uses for
  `LocalCache` files (`Chat_/Embedding_ <parameters>.json`).
- `LargeLanguageModelCacheMode mode()` — the mode of the cached operations; its
  `cacheNamePrefix()` starts the cache/file name.
- `K createCacheKey(String content)` — combines the configuration with the content into a key.
  This is the single point where caller-facing content strings become cache keys.

`ChatCacheParameter` and `EmbeddingCacheParameter` are the two concrete records — see
[Cache Keys](cache-keys.md).

`CacheParameter` also exposes `LargeLanguageModelCacheMode mode()`. Its
`cacheNamePrefix()` (`Chat` or `Embedding`) starts the cache name
`CacheManager` builds — `Chat_gpt-4o-mini_133742243` or `Embedding_text-embedding-3-small`,
colons sanitized to `__` and slashes to `--` — so caches of different modes never share a file.

## CacheType and LargeLanguageModelCacheMode

- `CacheType` enum: `LOCAL` (file-based local cache), `REDIS` (Redis-based local docker
  container), `REST_REDIS` (remote Redis instance accessible via a REST API). It selects the
  backend in `Cache.createByType`.
- `LargeLanguageModelCacheMode` enum: `EMBEDDING`, `CHAT`. It is embedded as a serialized field in
  each `CacheKey`, keeping the two caching domains apart (see the invariant above and
  [Cache Keys](cache-keys.md)). It also carries the `cacheNamePrefix()` (`Chat` / `Embedding`)
  with which `CacheManager` names the cache and its file, so chat and embedding caches never
  share a file even in the same directory.

## Focused tests

- `CacheTest` — local persistence and backward compatibility. Each test resets the
  `CacheManager` default instance with a `MapEnvironment` (`CACHE_HIERARCHY=LOCAL`,
  `CACHE_REPLACEMENT_STRATEGY=ERROR`) and builds a `LocalCache` directly over a `@TempDir` file
  using local `TestCacheKey`/`TestCacheParameter` helpers. Cases: `testWriteNewEntry` (entries
  land in the cache file after `flush`), `testRetrieveExistingEntry` (a fresh instance reads them
  back), `testObjectSerialization` (objects survive a Jackson round-trip), and
  `testBackwardCompatibility` (copies the legacy fixture
  `src/test/resources/cache/test-local-cache-sample.json` — content-UUID keys mapped to plain,
  unserialized string values — and reads all three entries, which is exactly the path where
  `convert`'s String fallback applies).
- Run with `mvn -q test -Dtest=CacheTest`.
- `CacheKeySerializationTest` — pins the exact serialized form of cache keys, asserting a
  byte-stable expected JSON for a chat key (with escaping-sensitive content) and an embedding
  key (`seed`/`temperature` pinned to `-1`, mode `EMBEDDING`). The JSON key addresses entries in
  Redis, so any change to property order, escaping, or whitespace invalidates all existing caches.
  Run with `mvn -q test -Dtest=CacheKeySerializationTest`.

```mermaid
classDiagram
    class Cache~K~ {
        +get(String, Class) T
        +put(String, String)
        +put(String, T)
        +containsKey(String) boolean
        +flush()
        +getCacheParameter() CacheParameter~K~
        +convert(jsonData, Class, ObjectMapper) T
        +getViaInternalKey(K, Class) T
        +putViaInternalKey(K, T)
        +createByType(CacheType, CacheParameter, cacheDir, mapper, environment) Cache
    }
    class CacheKey {
        +MAPPER ObjectMapper
        +toJsonKey() String
        +localKey() String
    }
    class CacheParameter~K~ {
        +parameters() String
        +createCacheKey(String) K
    }
    class CacheType {
        LOCAL
        REDIS
        REST_REDIS
    }
    class LargeLanguageModelCacheMode {
        EMBEDDING
        CHAT
    }
    Cache~K~ --> CacheKey : keyed by
    Cache~K~ --> CacheParameter~K~ : configured by
    CacheKey --> LargeLanguageModelCacheMode : includes mode
```
*Core cache abstractions: Cache is keyed by CacheKey, configured by CacheParameter, and dispatched by CacheType; `convert` centralizes JSON reading and the deprecated internal-key methods are the only content-bypassing path.*
