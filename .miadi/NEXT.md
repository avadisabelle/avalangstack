# What this capability file still needs

Written 2026-12-02, when Ava's hub (`avadisabelle/avadisabelle/.miadi/repository-mapping/`) first indexed this repository.

## Current reality
- `.miadi/capabilities.jsonl` lists 5 chain packages (`chains/`, npm 0.2.1) and 3 graph packages (`graphs/`, npm 0.3.0), each stated `released`. Local `package.json` and npm agree.
- Every row is `pending`.
- The graphs depend on the chains through their `package.json`, so `mw-repomap capabilities map` already sees who consumes what. Nothing to state for that.

## Next steps (local agent)
1. Write `--achieves` on each package row from its README (at most 55 words).
2. `ava-langchain-narrative-tracing` sends traces to Langfuse. If a Miadi package reads them, state it with `--consumer <miadi-capability://…>`.
3. On every release, rescan (`--check`), restate the stage from npm, push, then re-index Ava's hub: `mw-repomap capabilities index . <this clone> --write` from a clone of `avadisabelle/avadisabelle`.

## Questions, and who settles them
- Q1 (Guillaume or Ava's steward): affirm each row by reading it. An agent never affirms.
