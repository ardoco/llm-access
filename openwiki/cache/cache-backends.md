---
type: Architecture
title: Cache Backends
description: The LocalCache, RedisCache, and RestRedisCache backends and the UnifiedRedisClient seam that lets one Cache implementation serve both the Jedis and the REST-Redis transport.
tags: [cache, backends, integration, redis]
openwiki:
  roles: [architecture, integration, operations]
  change_kinds: [public-api, lifecycle]
  source_paths:
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LocalCache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisCache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisCache.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/UnifiedRedisClient.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisAdapter.java
    - src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisAdapter.java
  symbols: [LocalCache, RedisCache, RestRedisCache, UnifiedRedisClient, RedisAdapter, RestRedisAdapter]
  test_paths:
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheTest.java
    - src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisTest.java
  invariants:
    - LocalCache auto-flushes after more than MAX_DIRTY (50) modifications; writes are atomic via a temp file and a REPLACE_EXISTING copy.
    - LocalCache deletes a blank cache file at init and raises IllegalArgumentException naming the file when it cannot be read.
    - RedisCache and RestRedisCache fail fast: if PING fails at construction, they throw IllegalStateException and close the client.
    - Redis entries are hashes keyed by cacheKey.toJsonKey() with fields data and timestamp; timestamp is written but never read back.
    - RestRedisCache extends RedisCache and only overrides connection setup.
  validation_commands: ["mvn -q test -Dtest=CacheTest", "mvn -q test -Dtest=RestRedisTest"]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T18:21:15.831Z
sources:
  - id: openwiki-source-824a85d7be154153c14cda51
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/Cache.java
  - id: openwiki-source-4fd2e823addcf84d995a9216
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
  - id: openwiki-source-afc251b7258caad3fb7240df
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheParameter.java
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
  - id: openwiki-source-30f99b58023b3a9a8c01b6d4
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManagerTest.java
  - id: openwiki-source-80764162ff1e0089fe344077
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheTest.java
  - id: openwiki-source-7e60003d659d42622cedd355
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/ClearLocalCachesExtension.java
  - id: openwiki-source-77fcb76d829af13337d04708
    resource: repo://src/test/java/edu/kit/kastel/mcse/ardoco/llm/cache/RestRedisTest.java
  - id: openwiki-source-64200d22af4c9349864ef45c
    resource: repo://src/test/resources/META-INF/services/org.junit.jupiter.api.extension.Extension
generated: { by: "openwiki/0.9.0", at: "2026-11-30T18:21:15.831Z" }
---

# Cache Backends

Three backends implement `Cache<K>` (see [Cache Core](cache-core.md)). `CacheManager`
(see [Cache Hierarchy and Manager](cache-hierarchy.md)) stacks them into a hierarchy; this page
covers their storage layout and operational contracts.

## Backend composition

```mermaid
flowchart TD
    CacheIface["Cache interface"] -->|implemented by| LocalCache["LocalCache"]
    CacheIface -->|implemented by| RedisCache["RedisCache"]
    RestRedisCache["RestRedisCache"] -->|extends| RedisCache
    LocalCache -->|persists to| JsonFile["one JSON file per cache"]
    RedisCache -->|holds one| Seam["UnifiedRedisClient interface"]
    Seam -->|implemented by| RedisAdapter["RedisAdapter"]
    Seam -->|implemented by| RestRedisAdapter["RestRedisAdapter"]
    RedisAdapter -->|wraps| Jedis["Jedis UnifiedJedis"]
    RestRedisAdapter -->|wraps| RestClient["org.fuchss rest-redis Client"]
```
*Backend composition: both Redis transports plug into `RedisCache` through the `UnifiedRedisClient` seam; `LocalCache` stands alone.*

Two facts drive the design: local caching is a self-contained JSON file per cache, and Redis
caching has exactly one storage implementation (`RedisCache`) that is generic over the transport.

## LocalCache

`LocalCache<K>` (package-private) is a file-backed `Map<String, String>` persisted as JSON. All
mutating and reading methods are `synchronized`, so one instance can be shared across threads.

- **File:** `<cacheDir>/<name>.json`. `CacheManager` composes the name from the mode's name
  prefix (`Chat`/`Embedding`), an underscore, and `parameters()`; colons are replaced by `__` and
  forward/backward slashes by `--` so the file always lands directly in the cache directory (e.g.,
  `Chat_openai--gpt-4o-mini_1.json`); `ChatCacheParameter` joins model name and seed and omits
  temperature when it is `0.0`, keeping file names backward compatible with LiSSA's existing
  caches.
- **Within a file:** content is mapped to values via the key's `localKey()` — a deterministic UUID
  derived from the cached content (see [Cache Keys](cache-keys.md)) — so identical content always
  maps to the same entry.
- **Loading:** at construction, an existing non-blank file is read into memory; a blank file is
  deleted to guarantee a clean state; an unloadable file raises `IllegalArgumentException` naming
  the cache file.
- **Writes:** atomic — `write()` serializes the map to `<file>.tmp.json`, copies it over the
  target with `REPLACE_EXISTING`, and deletes the temp file. `write()` returns early when nothing
  is dirty.
- **Auto-flush:** the dirty counter increments only when a `put` stores a new or different value;
  once it exceeds `MAX_DIRTY = 50`, `write()` runs automatically. `flush()` is an explicit
  `write()`.
- **Instance sharing:** `LocalCache.forFile` — the factory every caller goes through, including
  `Cache.createByType` for `LOCAL` — keys a static `INSTANCES` map by the normalized absolute
  file path and registers a JVM shutdown hook on first use. All callers asking for the same file
  share one instance (this is what makes `CacheManager` memoization and multi-manager setups on
  one directory work); asking for the same path with unequal parameters throws
  `IllegalArgumentException`. On JVM shutdown, a dedicated thread (`llm-access-cache-flush`)
  flushes every live instance; a failing cache is logged and does not stop the others. Tests drop
  the registry with `LocalCache.clearInstances()` — the auto-detected JUnit extension
  `ClearLocalCachesExtension` applies this after every test and class so the hook cannot flush
  into deleted temporary directories.

Because the files are self-contained, the cache directory is the replication artifact — see
[Operations and Deployment](../operations/deployment.md).

## UnifiedRedisClient — the transport seam

`RedisCache` never talks to a concrete Redis client. It holds a `UnifiedRedisClient`, a public
`AutoCloseable` interface exposing exactly the operations the cache uses: `ping`, `exists`,
`hget`, `hset`, `close`. Its protected constructor accepts an already-connected client, which is
how `RestRedisCache` injects the HTTP transport — and how external code could plug in another
transport. Two package-private adapters implement the seam:

- `RedisAdapter` — wraps a Jedis `UnifiedJedis`; `ping` succeeds only when the reply equals
  `PONG`; `close` shuts the connection down.
- `RestRedisAdapter` — delegates `ping`, `exists`, `hget`, `hset`, `close` directly to
  `org.fuchss:rest-redis`'s `Client`.

## RedisCache

`RedisCache<K>` (package-private) stores each entry as a Redis hash:

- **Hash key:** `cacheKey.toJsonKey()` (the JSON form of the key — see [Cache Keys](cache-keys.md)).
- **Fields:** `data` (the stored value, serialized to JSON) and `timestamp`
  (`Instant.now().getEpochSecond()`). The timestamp is written on every `put` but never read back.
- `get` reads the `data` field and deserializes; `containsKey` uses Redis `EXISTS` on the hash
  key; `flush` is a no-op (Redis persists immediately). `get`/`put` are `synchronized`; the
  deprecated `getViaInternalKey`/`putViaInternalKey` mirror them for the internal-key path.

**Fail-fast:** `RedisCache.createRedisConnection()` reads `REDIS_URL` (unset or blank falls back
to `redis://localhost:6379`), builds a `RedisAdapter` over `redis.clients.jedis.RedisClient`, and
pings. If `PING` fails it closes the client and throws `IllegalStateException` ("Could not connect
to Redis. Make sure the container is up and running."). There is no silent fallback — pair a remote
backend with `LOCAL` (see [Cache Hierarchy and Manager](cache-hierarchy.md)) if you want a local
fallback layer.

## RestRedisCache

`RestRedisCache<K>` (package-private) extends `RedisCache` and overrides only connection setup.
It is for clients that can reach Redis only over HTTP (firewall / HTTP-only egress), using
`org.fuchss:rest-redis`'s `Client`.

- Reads `REST_REDIS_URI` (unset or blank falls back to `http://localhost:8080`),
  `REST_REDIS_USERNAME`, and `REST_REDIS_PASSWORD`. Username and password are optional; blank
  values are treated as unset and are sent as HTTP Basic auth only when set. The server itself has
  no auth/TLS — terminate them at a reverse proxy (see
  [Operations and Deployment](../operations/deployment.md)).
- Wraps the `Client` in a `RestRedisAdapter` and applies the same fail-fast contract: if `PING`
  fails, it closes the client and throws `IllegalStateException` ("Could not connect to Redis at
  <uri>").

All storage behavior (hash key, `data`/`timestamp` fields, no-op `flush`) is inherited from
`RedisCache`.

## Construction and wiring

`Cache.createByType` (see [Cache Core](cache-core.md)) requires a `cacheDir` for `LOCAL` and an
`ObjectMapper` for `REDIS` and `REST_REDIS` (throwing `IllegalArgumentException` otherwise) and
forwards the [Environment](../concepts/environment-provider.md) to the Redis-based backends so
they can read their connection settings. `LOCAL` routes through `LocalCache.forFile`, so the
instance-sharing rules above apply to every layer built by `CacheManager` as well.
`CacheManager` hands every layer of one hierarchy the same cache-file path (composed from the
mode's name prefix — `Chat_`/`Embedding_` — plus `parameters()`, sanitized with colons to `__`
and slashes to `--`, verified by the `Chat_openai--gpt-4o-mini_1.json` assertion in
`CacheManagerTest`) and one shared `ObjectMapper`; the Redis-based layers use the mapper but
ignore the file path, while `LocalCache` ignores the mapper and serializes with its own static
Jackson mapper.

## Adding a backend

1. Add a `CacheType` constant and a `case` in `Cache.createByType` (construct the backend from
   `CacheParameter` and, where needed, `cacheDir`/`mapper`).
2. Implement `Cache<K>` (or extend an existing backend like `RestRedisCache` extends
   `RedisCache`).
3. If it needs connection details, read them through
   [Environment](../concepts/environment-provider.md) and preserve the fail-fast PING contract so
   layering and conflict strategies remain safe.
4. Add tests mirroring `RestRedisTest` (Testcontainers where a real server is needed; the
   `@Testcontainers(disabledWithoutDocker = true)` annotation skips gracefully without Docker).

## Focused tests

- `CacheTest` — local backend persistence: new entries land in the cache file after `flush`, a
  fresh instance reads them back, `flushAll` writes the pending entries of every local cache,
  objects survive a Jackson round-trip, and legacy cache files stay readable (see [Cache
  Core](cache-core.md) and [Testing Strategy](../testing/strategy.md)). Run with
  `mvn -q test -Dtest=CacheTest`.
- `RestRedisTest` — Docker-gated (`@Testcontainers(disabledWithoutDocker = true)`) integration
  test: a Testcontainers `redis:latest` container plus an in-process `rest-redis` `Server` on a
  free port (configured via a generated `server_config.json`), with connection settings injected
  through a `MapEnvironment`. It covers the connection (also via
  `Cache.createByType(CacheType.REST_REDIS, ...)`), set/get with `null` for missing keys, and
  `HierarchicalCache` behavior across a local + REST-Redis pair: `NONE` returns the primary value
  and leaves the secondary unchanged, `OVERWRITE` overwrites the secondary after `flush`, `ERROR`
  throws `IllegalStateException` ("Cache inconsistency"), and a Redis-only value is backfilled
  into the local layer. Run with `mvn -q test -Dtest=RestRedisTest`.
