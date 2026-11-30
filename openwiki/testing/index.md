# Files

- [Testing Strategy](strategy.md) - How the llm-access suite verifies behavior — hermetic unit tests with @TempDir, MapEnvironment, and the auto-detected ClearLocalCachesExtension, CacheManager.setCacheDir/resetDefaultInstance isolation, pinned cache fixtures, the Docker-gated Testcontainers RestRedisTest, the credential-gated BifrostIntegrationTest, ArchUnit rules for cache-key completeness and the no-global-environment invariant, and the mvn verify gate.
