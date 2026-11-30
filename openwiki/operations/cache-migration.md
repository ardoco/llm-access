---
type: Operations
title: Cache Migration (0.2.x → 0.3.0)
description: The scripts/migrate_cache_0_3_0.py migration of local llm-access caches from the ≤0.2.x naming to the 0.3.0 mode-prefixed names — recognition and skip rules, UUID-key filtering, merging with conflict reporting, provider-prefix stripping, the dry-run report, and backup-dir safety.
tags: [cache, migration, operations, scripts, bifrost]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T18:21:15.831Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-5ccf2ec6bb6b16ecda9238be
    resource: repo://scripts/migrate_cache_0_3_0.py
  - id: openwiki-source-855ff655bdf1ca8f941195ab
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheKey.java
  - id: openwiki-source-4fd2e823addcf84d995a9216
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/CacheManager.java
  - id: openwiki-source-afc251b7258caad3fb7240df
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/chat/ChatCacheParameter.java
  - id: openwiki-source-acabfe13463ce32bcd989af3
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LargeLanguageModelCacheMode.java
  - id: openwiki-source-1f5a15e9c371ebda0b1a11b5
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/LocalCache.java
  - id: openwiki-source-9c0be2a8e438a2a14ff8210b
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/cache/RedisCache.java
  - id: openwiki-source-99c1b1a119adf90d8c3c650f
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/embedding/CachedEmbeddingCreator.java
  - id: openwiki-source-74ec3f5f99ed6a20eea5c444
    resource: repo://src/main/java/edu/kit/kastel/mcse/ardoco/llm/util/Bifrost.java
generated: { by: "openwiki/0.9.0", at: "2026-11-30T18:21:15.831Z" }
---

# Cache Migration (0.2.x → 0.3.0)

Version 0.3.0 of `llm-access` changes the identity of local cache files. Files that 0.2.x named
`<CallerClass>_<params>.json` (with `/` sanitized to `--` in model names) are named
`Chat_<params>.json` or `Embedding_<params>.json` in 0.3.0, because the cache name now starts with
the cache mode's [name prefix](../cache/cache-hierarchy.md) instead of the calling class. 0.3.0 also
removes the provider prefix from Bifrost Redis keys (see
[Bifrost Gateway Integration](../integrations/bifrost.md)). Existing cache directories are still
valuable — they are the [replication packages](deployment.md) of past runs — so the repository ships
`scripts/migrate_cache_0_3_0.py`, a Python 3 script that merges the old files into the new names.

The script needs only Python 3 and runs on Linux, macOS, and Windows (`py` instead of `python3`).
It is an offline, run-once-per-directory tool, not part of the library. The original files are
**moved, never deleted**.

## Invocation

```
python3 scripts/migrate_cache_0_3_0.py <dir> [--dry-run]
    [--strip-provider-prefix[=openai,ollama|all]] [--backup-dir PATH]
```

| Argument | Meaning |
| --- | --- |
| `<dir>` | the cache directory to migrate; it must exist, otherwise the script prints `error: not a directory` and exits with code 2 |
| `--dry-run` | plan and report only; nothing is read-modified, and the report ends with `dry run - nothing written` |
| `--strip-provider-prefix[=PROVIDERS]` | additionally strip provider prefixes from **chat** files; without a value the default list is `openai,ollama`, with `=all` every prefix is stripped (details below) |
| `--backup-dir PATH` | where the original files are moved; default `<dir>/pre-0.3.0-backup` |

Exit codes: `0` when the run produced no conflicts and skipped nothing, `1` when conflicts or
skipped files remain (so CI and shell scripts can treat a migration as not fully clean), `2` for
usage errors and a missing directory. Because every source file is preserved in the backup
directory, the migration is reversible by hand.

## What the script recognizes

The scanner walks `<dir>` in sorted order and classifies every entry by two patterns defined at
the top of the script:

- `NAME_RE = ^([A-Za-z0-9$]+)_(.+)\.json$` — the legacy `<Origin>_<params>.json` layout. The
  *origin* (letters, digits, `$` up to the first underscore) is the caller class of 0.2.x; the
  *params* part is everything after it.
- `KEY_RE = ^[0-9a-f]{8}-…-[0-9a-f]{12}(_fixed_[0-9]+)?$` — the keys llm-access actually writes:
  content UUIDs from [`KeyGenerator`](../cache/cache-keys.md), plus the
  `<uuid>_fixed_<tokens>` variants of the truncated-embedding recovery path in
  `CachedEmbeddingCreator`. Foreign caches in the same directory (for example ARDoCo's
  `<MODEL>-cache.json`) do not carry UUID keys and are left alone.

A file is only migrated when **every** key in it matches `KEY_RE`; anything else is reported as
`SKIPPED <name>: not an llm-access cache (keys are not UUIDs)`.

The full decision flow, including the skip rules:

```mermaid
flowchart TD
    Scan["plan(): scan the directory<br>sorted, regular files only"] -->|"ends with .tmp.json"| SkipTmp["SKIPPED temporary file"]
    Scan -->|"name starts with Chat_ or Embedding_"| Keep["left untouched - already 0.3.0"]
    Scan -->|"NAME_RE does not match"| SkipName["SKIPPED name does not match"]
    Scan -->|"invalid JSON or not an object of strings"| SkipLoad["SKIPPED unloadable content"]
    Scan -->|"blank file"| Empty["EMPTY - moved to backup without merging"]
    Scan -->|"keys are not UUIDs"| SkipKeys["SKIPPED not an llm-access cache"]
    Scan -->|"value kind does not fit"| SkipKind["SKIPPED content does not match kind"]
    Scan -->|"recognized legacy file"| Strip{"does the params start<br>with a provider prefix?"}
    Strip -->|"BifrostEmbeddingCreator origin,<br>or chat prefix in the strip list"| StripOn["strip the prefix"]
    Strip -->|"chat file with unselected prefix"| KeptPrefix["keep the prefix - add a NOTE"]
    Strip -->|"no prefix segment"| Plain["params unchanged"]
    StripOn --> Target["target = Chat_ or Embedding_ plus params and .json"]
    KeptPrefix --> Target
    Plain --> Target
    Target --> Clash{"case-insensitive clash with an<br>existing or planned file?"}
    Clash -->|"yes"| SkipCase["SKIPPED target differs only in case"]
    Clash -->|"no"| Merge["merge all sources key by key<br>first source owns repeated keys"]
    Merge --> Apply["apply(): write the merged target atomically,<br>then move every source into the backup dir"]
    Empty --> Apply
```

*The plan() decision flow: legacy files are classified, filtered by key shape, grouped into
`Chat_`/`Embedding_` targets, and either merged or reported as skipped; apply() then writes
targets and moves sources into the backup directory.*

The skip rules in detail:

- **Temporary files** (`*.tmp.json`) are skipped as `temporary file`. This is exactly the temp
  pattern [`LocalCache`](../cache/cache-backends.md) writes during normal operation
  (`<file>.tmp.json`), so leftovers from a crashed application never look like caches.
- **Already-0.3.0 files** — names starting with `Chat_` or `Embedding_` — are neither migrated nor
  reported; they are left untouched. They do participate in the case-clash check below.
- **Unloadable files** are skipped with the reason from the loader: `invalid JSON (…)` or
  `not a JSON object of strings`. A cache file must be a JSON object whose every value is a
  string, because that is the serialization `LocalCache` maintains (`Map<String, String>` of
  localKey → serialized value); a file of any other shape is not an llm-access cache.
- **Kind mismatch** is the file-level sanity check: for an `Embedding_` target every value must be
  a JSON string containing a list of numbers (`_is_number_list` — the serialized `float[]`
  embeddings), for a `Chat_` target none may be (chat values are serialized `AiMessage` objects).
  A file whose values disagree with the kind its origin implies is skipped with
  `content does not match kind (embedding|chat)`.
- **Blank files** that match `NAME_RE` are special: they are *not* merged and not skipped, but
  reported as `EMPTY <name>: nothing to merge, moved to backup` and simply moved to the backup
  directory. (A blank *target* file is treated as empty content rather than unreadable.)

## Provider-prefix stripping

0.2.x stored Bifrost model names with their provider prefix, sanitized as `--` in file names —
`BifrostEmbeddingCreator_openai--text-embedding-3-small.json` or a chat file with params
`openai--gpt-4o-mini_42`. 0.3.0 strips the prefix from all cache identities
(`Bifrost.cacheModelName`), so the migration has to decide per file whether the first params
segment before `--` is such a prefix:

- **Embedding files with origin `BifrostEmbeddingCreator` are stripped unconditionally.** The
  origin names the creator, so the prefix is unambiguous: the file becomes
  `Embedding_text-embedding-3-small.json`, shared with the native OpenAI creator in 0.3.0.
- **Embedding files of other creators are never stripped** — their model names may legitimately
  contain `/` (sanitized `--`), and there is no evidence the segment is a provider.
- **Chat files keep a possible prefix by default.** A legacy chat file's origin is a caller class,
  which cannot tell Bifrost from any other platform; the provider prefix only ever shows up as a
  params segment, and stripping one on a guess could corrupt files of platforms whose model names
  really do contain `/`. Only chat files whose first params segment is one of the selected
  providers — `openai,ollama` by default, the Bifrost providers that map to native llm-access
  platforms — are stripped. `--strip-provider-prefix=all` strips *any* first segment, mirroring
  `Bifrost.cacheModelName` in Java, but it also affects other platforms' model names that
  contain `/` (e.g., Ollama `hf.co/...`), so decide per directory.

The report keeps the decision visible. Every chat file that kept a possible prefix produces a NOTE
line naming it and the exact rerun switch:

```
NOTE <name> -> <target> keeps '<prefix>--'; if it was written for Bifrost, 0.3.0 will not find it:
rerun with --strip-provider-prefix=<prefix> (or =all)
```

The wording is literal: an entry that stays under a prefixed target name is unreachable for
0.3.0, which looks up caches under the stripped name only. Check the NOTE lines after a dry run
and rerun with the suggested value before doing the real migration.

## Merging, conflicts, and the backup directory

Files that compute the same target are merged. Merge order is the sorted file order, and the first
source of a key owns it: a later source whose key already exists with a *different* value is
dropped, and the conflict is reported as
`CONFLICT in <target>, key <key>: kept value from <kept>, dropped value from <dropped>`. Conflicts
mean the same prompt produced different answers (for example, on a nondeterministic platform), so
the first-wins rule is deliberate — but it is reported, and with exit code 1, so it can never
happen silently. When a target file already exists (for instance from a previous partial run), its
entries are read first and count as the owner of their keys; an unreadable target skips its whole
group.

On case-insensitive file systems (Windows, macOS) targets that differ only in case would
overwrite each other, so a case-clashing group is skipped entirely with
`target <target> differs only in case from <other>`.

`apply()` — skipped under `--dry-run` — performs two moves per target group:

1. **Write the merged target atomically.** A temporary file is created inside the cache directory,
   filled with the merged JSON, and `os.replace`d over the target. `mkstemp` creates files with
   owner-only permissions, so the replacement copies the permissions of the file being replaced —
   or, for a new target, of the first source — keeping multi-user cache directories usable.
2. **Move every source into the backup directory.** The backup dir is created if needed, and
   names that would collide there get a numeric suffix (`name.1`, `name.2`, …) so no file is ever
   overwritten. Blank legacy files go through the same backup move without merging.

Nothing is deleted: the merged result appears under the new name, and every original file remains
in the backup directory.

## What is not migrated

- **Redis entries are not migrated.** Entries written for Bifrost models by 0.2.1 have the
  provider prefix inside their serialized cache key (`toJsonKey`), which is the exact Redis hash
  key; 0.3.0 looks those entries up without the prefix, so the old keys are simply no longer hit.
  Affected Redis caches either grow their entries again or are flushed manually — there is no
  Redis-side equivalent of this script.
- **A cache directory in active use must not be migrated.** The script's own docstring warns not
  to run it while the caches are in use by a running application: `LocalCache` instances hold
  entries in memory, write through `<file>.tmp.json`, and flush on JVM shutdown, so a concurrent
  migration can interleave with those writes and lose or corrupt data. Stop the application first.

## Recommended workflow

1. Stop the application that owns the cache directory.
2. Run `python3 scripts/migrate_cache_0_3_0.py <dir> --dry-run` and read the report: entry counts
   and per-source `+N new` contributions per target, `CONFLICT`, `EMPTY`, `SKIPPED`, and the NOTE
   lines for unstripped chat files. `nothing to migrate` means the directory holds nothing
   recognizable.
3. If NOTE lines appear for files that were written through Bifrost, rerun with the suggested
   `--strip-provider-prefix` value.
4. Run without `--dry-run`. Exit code `0` with no `SKIPPED`/`CONFLICT` lines is a clean migration;
   anything else deserves a look at the report before the backup directory is kept or discarded.
5. Point a 0.3.0 run at the migrated directory and verify a few cache hits before deleting the
   backup.
