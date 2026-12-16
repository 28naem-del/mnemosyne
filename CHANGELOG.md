# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.0-rc.5] - 2026-12-16

The fifth 3.0.0 release candidate, published on the `next` channel (`npm install mnemosy-ai@next`, or pin `mnemosy-ai@3.0.0-rc.5`); npm `latest` stays 2.0.0. It carries the changes below on top of rc.4. The main one is a security fix for the optional local-model add-on: the packaged [docs/LOCAL-MODELS.md](docs/LOCAL-MODELS.md) and both of the provider's setup errors now give the dependency override that keeps `tar` out of the install and the clean reinstall it needs, and the provider rejects `sharp` releases before 0.35.5. If your application uses `mnemosy-ai/providers/local`, you have to change your own `package.json` and reinstall (first item under Security); other users need no action for this fix. The benchmark numbers in the rc.2 section were measured on the rc.2 tree.

### Security

- **Action required if you use the optional local models** (`mnemosy-ai/providers/local` with `@huggingface/transformers`). Upgrading `mnemosy-ai` alone does not change what your application installs, because a library's own npm overrides do not reach the application. In your application's root `package.json`: keep the direct dependency exact, `"@huggingface/transformers": "3.8.1"` (replace a `^3.8.1` range); set the override to `"overrides": { "@huggingface/transformers@3.8.1": { "sharp": "0.35.5", "onnxruntime-node": "1.31.1" } }`, which replaces the earlier override that held only `"sharp": "0.35.4"`; if `@huggingface/transformers` was already installed, delete `node_modules` and `package-lock.json` (a plain `npm install` over the old tree keeps the nested `onnxruntime-node@1.21.0` and its `tar`); then run `npm install` and `npm audit --omit=dev`, which must not report `tar` or `sharp`. This release rejects `sharp` 0.35.4, so an application still on the earlier override cannot start a local model until it makes this change. If you embedded memories through this optional path before the change, re-index them. The same override also works for applications that still run 2.0.0 or 3.0.0-rc.4. Not affected: the default local ONNX embedder (`bge-small-en-v1.5`), which does not use transformers, and a plain `npm install mnemosy-ai` without the optional runtime. Full steps: [docs/LOCAL-MODELS.md](docs/LOCAL-MODELS.md).
- Optional local models (`mnemosy-ai/providers/local`): `@huggingface/transformers@3.8.1` pins `onnxruntime-node@1.21.0`, whose install script depends on `tar` 7 (high-severity advisories fixed only in `tar` 8). [docs/LOCAL-MODELS.md](docs/LOCAL-MODELS.md) and the provider's error guidance now add `"onnxruntime-node": "1.31.1"` to the application's scoped override and raise the `sharp` override from 0.35.4 to 0.35.5 (GHSA-wq5f-xc86-pv6w). With both, the optional install contains no `tar`. Moving `onnxruntime-node` from 1.21.0 to 1.31.1 can change this path's embedding vectors slightly on any platform while the embedding identity stays the same; re-index memories embedded through this optional path before the override. The reviewed optional consumer lock used by CI was regenerated with the same override (85 records, no `tar`) and `scripts/prepare-consumer.mjs` rejects an optional lock that contains `tar` or a nested `onnxruntime-node`. The runtime `sharp` check now requires >=0.35.5 (see the next entry).
- Optional local models: the provider's runtime check now rejects `sharp` releases before 0.35.5 (it accepted 0.35.4, the override in earlier instructions), with the same setup guidance. The first error when `@huggingface/transformers` is missing or fails to load keeps its text ("Install optional @huggingface/transformers@3.8.1 to use local CPU models") and now continues with the safe setup: the exact `3.8.1` pin, the scoped `sharp`/`onnxruntime-node` overrides, deleting `node_modules` and `package-lock.json` first if the runtime was already installed, `npm install`, then `npm audit --omit=dev`, and a pointer to `docs/LOCAL-MODELS.md` in the installed package. Following the old message alone installed `onnxruntime-node@1.21.0` with its vulnerable `tar`. [docs/LOCAL-MODELS.md](docs/LOCAL-MODELS.md) now says that an application that already had the runtime must delete `node_modules` and `package-lock.json` before reinstalling (a plain `npm install` keeps the old nested copy and its `tar`), and that `npm audit --omit=dev` is the check. `scripts/consumer-locks/README.md` no longer calls `provenance.json` an npm output; it is the acquisition record.

### Added

- `recallHybrid` and `compileHybrid` take `fusionWeights: { lexical, dense }` (each 0-1000, default 1): each channel contributes `weight / (rrfK + rank)` to the fused score. Without it, or at 1/1, the fusion is the unweighted one it always was, bit for bit.
- Matched benchmark: `--engine-opts '<json>'` merges engine configuration over the harness's own for every Mnemosyne row, so a tuning run needs no new flag. Sections: `memory` (`createLocalMemory` options such as `rrfK`), `hybrid` (`rrfK`, `fusionWeights`, `rerankTopN`, `maxCandidates`), `embedder` and `reranker` (ONNX `batchSize`, `threads`). `{}` (the default) is the previous configuration: rerank top-N 50, ONNX batch 32, onnxruntime's default thread count. The raw report records the request and the merged configuration under `matched.engineOpts` and `matched.engineConfig`, and parts with different engine options refuse to merge. The `benchmark-matched` workflow has matching `engine_opts` (default `{}`) and `stride` (default `1`; above 1 runs one unsharded job) inputs, and its summary names the rerank top-N the run used instead of always printing 50.

### Changed

- The repository's `Dockerfile`, which [docs/deployment.md](docs/deployment.md#container) tells you to build with `docker build --target production`, now pins its `node:24-alpine` base image by digest in both stages.

### Documentation

- `benchmarks/PROTOCOL-2026-10.md` amendment 1, before any HOLDOUT run: full-corpus rows are labelled "includes TUNE"; a difference within 0.5 recall points or 0.005 MRR is a tie (and the same tolerance defines "no regression"); reranked rows are labelled "with reranker; Mem0 has none"; the latency bar is one unsharded GitHub Actions job on a LongMemEval-S HOLDOUT stride-3 subset at K = 10 with all three rows on one machine; the baseline is pinned to `9afb98e` (run 40866695886); every HOLDOUT run in the Actions history is listed in the report; Mem0 `infer:true` is LoCoMo only under a $25 cap; Mem0's default OpenAI embedder is not run, and the LongMemEval-S distractor overlap is disclosed.
- Repository supply-chain and governance files for grant review, with no runtime change: GitHub Actions are pinned to commit SHAs and workflow permissions are set per job; OpenSSF Scorecard and CodeQL workflows are added; after the entire publish job succeeds (including MCP Registry publication), the workflow generates a source-tree CycloneDX SBOM and attaches it when a GitHub Release for the tag already exists; `SECURITY.md` retains the established private reporting email rather than advertising unconfirmed advisory or dedicated-mailbox channels; new `THREAT-MODEL.md`, `GOVERNANCE.md`, `MAINTAINERS.md`, `.github/FUNDING.yml` and a devcontainer. The README company line is "Built by Aristotle Intelligence Inc. (Delaware)".
- Published the 29 October 2026 Zep Cloud matched run: [`reports/matched-run-2026-10-29-zep.md`](reports/matched-run-2026-10-29-zep.md), with the gzipped raw reports, their SHA-256 hashes, `summary.json`, a `verify.mjs` that re-derives every value from the per-question records, and the secret-free run scripts. `COMPARISON.md` and the README now point to it instead of saying Zep was not run or in progress; Graphiti stays marked not run.
- Wherever the documentation and the website call backup bundles plaintext, they now add that bundles made with `--encrypt` are passphrase-encrypted.
- The README notes when this repository and the separate Python repository were created.

## [3.0.0-rc.4] - 2026-10-29

The fourth 3.0.0 release candidate, published on the `next` channel (`npm install mnemosy-ai@next`, or pin `mnemosy-ai@3.0.0-rc.4`); npm `latest` stays 2.0.0. It carries the changes below on top of rc.3, among them `mnemosy dependencies --holds` with `--review DIGEST --accept|--reject` for what the premise guard holds, `mnemosy bisect` on the store's own retrieval path, hybrid included, and encrypted whole-database backups that include the consolidation signing key. The benchmark numbers in the rc.2 section were measured on the rc.2 tree.

### Added

- A Claude Code plugin marketplace: `.claude-plugin/marketplace.json` (marketplace `mnemosy-ai`) lists one plugin, `mnemosyne`, in `integrations/claude-code/`. The plugin version is 3.0.0-rc.4 and it starts `npx -y -p mnemosy-ai@next mnemosy mcp` with one database per project at `${CLAUDE_PROJECT_DIR}/.mnemosyne/memory.sqlite`. Validated with `claude plugin validate` and installed with Claude Code 2.1.301 from a local checkout and from the GitHub marketplace (`claude plugin marketplace add 28naem-del/mnemosyne`).
- `mnemosy dependencies --holds` and `listPremiseHolds` (from `mnemosy-ai/dependencies`) list what the premise guard holds: each held dependent with the changed premise, the correction that changed it, the co-use count and the task, ledger and trace ids, as a proposal with a digest. `--review DIGEST` (and `reviewDependency`) now decide a hold as well as an inferred proposal, so a pair with a single successful co-use can be reviewed from the CLI. Accept links the dependent to the premise's current version through `correct()` (or `linkPremise` for a skill), so the next correction cascades; reject releases the hold and needs `--reason`. Either decision writes a `dependency` receipt that releases the hold. Automatic inference still needs two co-uses. See [docs/DEPENDENCIES.md](docs/DEPENDENCIES.md#the-premise-guard).
- `integrations/hermes/`: a Hermes portable plugin (`mnemosy-ai`: one MCP server pinned to `mnemosy-ai@3.0.0-rc.4` and one skill). Not tested under Hermes and not listed in the Hermes plugin catalog.
- Encrypted whole-database backups that include the consolidation signing key (audit S07). `backupLocalDatabase({ ..., encryption: { passphrase } })` and `mnemosy operations --action backup --encrypt` write a format-2 bundle (`MNEMOSYNE-BACKUP2`) with built-in `node:crypto` only: scrypt (N=2^15, r=8, p=1, random 16-byte salt) derives a 32-byte key for AES-256-GCM with a random 12-byte nonce. The ciphertext holds the SQLite snapshot and, when `<db>.consolidation.key` exists, its PEM bytes (`includeSigningKey` / `--include-signing-key` makes the key required). `verifyLocalBackup` and `restoreLocalBackup` take the same `encryption` option. A restore checks the GCM tag, the inner digests and SQLite integrity before it publishes anything. It then writes the key to `<new db>.consolidation.key` (`0600`, never overwriting a file), so `mnemosy consolidate --verify-chain` passes with the restored key pinned. The CLI reads the passphrase from `MNEMOSYNE_BACKUP_PASSPHRASE` or `--passphrase-file FILE` (mode `0600`) and refuses `--passphrase`. The envelope is not age-compatible; each field is documented in [docs/OPERATIONS.md](docs/OPERATIONS.md#encrypted-bundles). Plain (format 1) bundles are unchanged and never carry the key.
- `mnemosy operations --action restore` and `mnemosy consolidate --verify-chain` warn on stderr when a store has consolidation receipts but no `<db>.consolidation.key` beside it (audit S07).

### Changed

- **Semver-relevant:** `mnemosy bisect` now re-executes the store's own retrieval path instead of always the lexical one. A new `--retrieval auto|lexical|hybrid` option defaults to `auto`, which picks hybrid when the store has stored vectors for the bundled embedding model on the agent's records (a hybrid recall writes them) and lexical otherwise, so a store that only ever retrieved lexically bisects as before. On hybrid the auditor is opened with `requireEmbedder`, so a missing model fails with a message naming `npm run setup:embedder` and `--retrieval lexical` instead of quietly bisecting lexically; an `hnsw` dense index (named in `MNEMOSYNE_INDEX_MODE` or recorded in the database) is refused before the store is opened, with the kernel's reason. The JSON report gains `retrievalSelection` (`requested`, `mode`, `signal`). `--retrieval lexical` restores the old behaviour. See [`docs/CLAIMS.md`](docs/CLAIMS.md) and [`docs/vision/V0.md`](docs/vision/V0.md#bisect).
- Semver-relevant (`mnemosy-ai/operations`, additive): `MemoryOperationError.code` adds `passphrase-required` and `decryption-failed`, and a new exported `MemoryOperationErrorCode` type names the union. `backupLocalDatabase`, `verifyLocalBackup` and `restoreLocalBackup` gain overloads: calls without `encryption` keep their exact types and results, and calls with it return `EncryptedBackupReceipt` or a union with `EncryptedRestoreReceipt`. New exported types are `BackupDatabase`, `BackupContent`, `BackupEncryption`, `EncryptedBackupManifest`, `EncryptedBackupReceipt` and `EncryptedRestoreReceipt`. Code that switches exhaustively on the error code needs the two new cases.
- `mnemosy dependencies`: a `--review` digest that matches nothing now fails with "No current proposal or hold has that digest", and a missing mode with "exactly one of --infer, --holds or --review DIGEST".
- Publish workflow: a re-dispatch for a version npm already has skips `npm publish` and runs the remaining steps, so the MCP Registry step can be retried. The 3.0.0-rc.3 run failed at the `mcpName` wait after `npm publish` succeeded and could not be re-run.

### Security

- Backup secrets stay off the command line: `mnemosy operations` rejects `--passphrase VALUE` with an error that names the safe sources and does not echo the value. It also refuses a `--passphrase-file` that group or others can read or write. The consolidation signing key is never written to a plain bundle: `--include-signing-key` without `--encrypt` is an error. Receipts and errors contain the key's public `keyId` only, never the passphrase or key bytes.

### Fixed

- The documented contributor path (`npm ci --ignore-scripts`, then `npm test`) no longer crashes 18 hnsw tests with "Could not locate the bindings file". `hnswAvailable()` now loads the `hnswlib-node` native addon instead of only resolving the package, so a host where the package is installed but its addon was never built reports it unavailable, as it does when the package is absent. Its tests then skip as `[env:hnsw]` and the post-test env-gate check names the fix, now `npm rebuild hnswlib-node`. The four differential tests that compared the hnsw index inside an untagged test are split into a sqlite-vec test and an `[env:hnsw]` test. `CONTRIBUTING.md` and `AGENTS.md` list `npm run build`, `npm rebuild hnswlib-node`, `npm run setup:embedder` and `npm run setup:reranker` after `npm ci --ignore-scripts`, as CI runs them.

### Documentation

- README: the MCP Registry badge is enabled (`io.github.28naem-del/mnemosyne` 3.0.0-rc.3 is listed), and the Claude Code plugin install from GitHub is labelled Tested. `docs/DEMO.md` runs the demo from `mnemosy-ai@next` instead of the 3.0.0-rc.2 pin. `integrations/hermes/README.md` warns that the first `npx` download can exceed Hermes's 60 s connect timeout, and states the untested runtime question more precisely.
- README "Install and connect an agent" has one subsection per host, each labelled Tested or Documented: Claude Code (plugin, `.mcp.json`, `claude mcp add`), Cursor (an "Add to Cursor" link and a project `.cursor/mcp.json`; documented), Codex (`codex mcp add` plus a `config.toml` table with `startup_timeout_sec = 60`; configuration checked with codex-cli 0.153.4, not run in a Codex session) and Hermes Agent (a `~/.hermes/config.yaml` entry; documented, not tested). `llms.txt` lists the plugin install commands.
- `COMPARISON.md` says the matched run was not re-run on 3.0 as of 2026-10-29 and that no Zep or Graphiti run had been published by then, instead of calling both in progress. `docs/CLAIMS.md` cites all three 1M-record gate runs for the p95 range (139.40 ms in run 1 to 223.29 ms in run 3), not only run 1.
- `COMPARISON.md` no longer says `bisect` explains a wrong answer. It says, as `docs/CLAIMS.md` does, that `bisect` finds the records that push known expected records out of the top k: it needs the expected records and judges retrieval, not a generated answer.

### Development

- A seeded 2,000-record bisect case on the hybrid path (`src/evaluation/bisect-hybrid.ts`, the demo's moment-3 store with a deterministic hashed embedder and the reranker off) isolates the seeded record with precision 1.00 on the exact scan and on the sqlite-vec index, with Oracle B re-executing hybrid and re-embedding no passage. `tests/local-bisect-hybrid-2k.test.ts` runs it on every CI host with no model and checks it against the committed [`reports/bisect-hybrid-2k.md`](reports/bisect-hybrid-2k.md), written by `npm run benchmark:bisect-hybrid`.
- A `mcp-registry` GitHub Actions workflow (`workflow_dispatch`, input `release_tag`) publishes `server.json` to the MCP Registry for a release whose npm version is already published, without touching npm. It checks that the tag, `package.json` and `server.json` versions agree, waits for npm to report the version's `mcpName`, downloads and cosign-verifies `mcp-publisher` v1.8.6, validates `server.json`, logs in with GitHub OIDC (no token or PAT), publishes, and fails unless the registry then lists that version. It covers the 3.0.0-rc.3 case, where npm published but the registry steps of `publish.yml` did not run.
- `publish.yml` now waits about 5 minutes (20 tries, 15 s apart) for npm to report the published version's `mcpName` before the MCP Registry steps, up from about 1 minute (6 tries, 10 s apart). For 3.0.0-rc.3 npm took about 3 minutes, so the wait timed out and the registry publish was skipped.
- The `benchmark-matched` workflow takes a `max_parallel` input (default 12, an integer from 1 to 256) that caps how many bench jobs run at once, so a full run leaves runner slots for pull-request CI. A run with a single bench job no longer fails in the assemble step with "no artifact". No code path or published number changed.
- `benchmarks/competitors` pins `zod` to 4.6.7 through `overrides` (Dependabot alert #41, GHSA-mrhx-c7xc-m3w5, vulnerable below 4.6.6). `mem0ai` 3.1.8 and `@getzep/zep-cloud` 3.28.0 stay pinned; they declare zod ^3 and now resolve 4.6.7. A 20-question LoCoMo dry run of mem0-oss gave identical results on both zod versions. The npm package does not include `benchmarks/`, and the root package already depends on zod ^4.6.7.

## [3.0.0-rc.3] - 2026-10-29

The third 3.0.0 release candidate, published on the `next` channel (`npm install mnemosy-ai@next`, or pin `mnemosy-ai@3.0.0-rc.3`); npm `latest` stays 2.0.0. It carries the fixes, security changes and documentation below on top of rc.2. The benchmark numbers in the rc.2 section were measured on the rc.2 tree.

### Documentation

- README: an offline demo command (one download, then offline) with its PROOF lines, a Claude Code one-liner and a contents line on the first screen; npm badges now read the `latest` and `next` dist-tags instead of fixed versions; a note that this project is separate from mnemosyne-oss/mnemosyne (`mnemosyne-memory` on PyPI). The same note is in `AGENTS.md`, `llms.txt` and the issue chooser.
- Added `CITATION.cff` for the 2.0.0 release and a documentation issue form.
- The issue chooser links GitHub Discussions for questions and ideas.
- README: a recording of one real `mnemosy demo` run from npm `next` (`assets/demo.gif`), regenerated by `vhs assets/demo.tape`. Both files are excluded from the npm package.
- README and `llms.txt` name 3.0 the breakthrough release. The label adds no capability or number: it covers exact replay, corrections that retire dependents, `bisect`, the poisoning gate and reversible consolidation with receipts, each already documented and tested.
- Public claims now say what the code does. A new [docs/CLAIMS.md](docs/CLAIMS.md) lists each public claim with its conditions and the file that backs it; the README, `llms.txt` and `docs/README.md` link to it. No code changed. Corrections across the README, `llms.txt`, `site/`, `docs/` and `BENCHMARKS-TRUST.md`:
  - **Bisect** needs the expected (gold) records of a failed retrieval and judges retrieval, not a generated answer; the `mnemosy bisect` CLI is lexical only, and `bisect` is not a public package export in 3.0.0-rc.2. Replay and `bisect` are no longer called new in 3.0: both shipped in 2.0.0, and 3.0 adds the hybrid path in the kernel.
  - **Bisect timing:** one figure everywhere, 0.40 s in the recorded run of 2026-10-28 (`site/demo-five.json`), with "times vary by machine" and the 60 s bar from `tests/breakthrough-demo.test.ts`. The 3.0.0-rc.2 notes below quote other bisect times (a documented run and a range of re-runs); no report in the repository backs them, so they are no longer quoted elsewhere.
  - **Consolidation:** a pass is kept when aggregate lexical coverage on the recorded replay set does not drop, which is weaker than the unconditional non-regression the 3.0.0-rc.2 notes state. A rollback restores the identical state hash only when nothing was written after the pass. The gate is off in the standard MCP setup; [Turn the gate on](docs/CONSOLIDATION.md#turn-the-gate-on) is the SDK recipe.
  - **Corrections** retire the memories recorded as depending on a source (declared, or inferred and accepted), not all dependents.
  - **Signatures** prove possession of the signing key, not that the gate ran ([CONSOLIDATION-SIGNING.md](docs/CONSOLIDATION-SIGNING.md#what-a-signature-means)).
  - **Backups** do not include the consolidation signing key `<db>.consolidation.key`; [OPERATIONS.md](docs/OPERATIONS.md#the-consolidation-signing-key) says how to back it up and restore it.
  - PrecisionMemBench: the 7 misses belong to our metadata-based configuration, not to a limit of the protocol. The rc.2 latency figures come from a harness that is not committed, and the pages now say so. `cacheSize` bounds are stated per sign (524,288 pages; 2,097,152 KiB). The engine creates the database directory itself. The lifecycle diagnostic is 15/16 with compiled context and 13/16 with raw retrieval. The install snippets choose one channel, and a bare `npx` demo command that names no package is replaced. The site uses the README tagline, "The next agent starts wiser.", everywhere.
- `NOTICE.md` and `docs/LOCAL-MODELS.md` attribute what the default local path actually uses: the `bge-small-en-v1.5` embedder (MIT) and the MiniLM cross-encoder reranker (Apache-2.0), run by the required `onnxruntime-node` (MIT), plus the optional `hnswlib-node` (Apache-2.0) and `sqlite-vec` (MIT or Apache-2.0) indexes, each with its upstream link. Before, they described only the optional Transformers.js path and called every model Apache-2.0. `NOTICE.md` also lists the MCP server SDK as Apache-2.0 (its package license), not MIT.
- `COMPARISON.md` dates the matched competitor run (14–15 September 2026, 2.0.0-rc.8 tree, not re-run on 3.0), says the headline row compares our reranked path with Mem0's unreranked search, states Mem0's `infer:true` default as the mem0ai 3.1.8 `add()` default, and words the Zep/Graphiti "not run" reasons as dated observations of this harness. No number changed.

### Added

- `verifyConsolidationChain` takes an optional `expectedHead`: the `head` of an earlier verification, kept outside the database. Verification fails unless a receipt with that digest is still in the chain, so deleting the last receipts, or all of them, at or before that checkpoint is detected; `prevDigest` links alone cannot see tail truncation. Without it, `ok` means the receipts present are intact, not that none are missing; `docs/CONSOLIDATION-SIGNING.md` now says so in the threat model (audit finding S06).
- `server.json` describes the package for the official MCP Registry as `io.github.28naem-del/mnemosyne` (npm package `mnemosy-ai`, stdio transport), and `package.json` declares the matching `mcpName`, which the registry checks against the published npm version.
- `npm run benchmark:matched -- --split tune|holdout|all` scores only the questions in a committed TUNE or HOLDOUT split: LoCoMo by conversation (4 TUNE, 6 HOLDOUT), LongMemEval-S by question, stratified by type (150 TUNE, 350 HOLDOUT), both drawn with seed 20261029. The id lists are in `benchmarks/splits/`, written by `npm run benchmark:splits`, and a test checks that they equal a regeneration and are disjoint and complete. `all`, the default, is the previous behaviour. `benchmarks/PROTOCOL-2026-10.md` fixes the splits, metrics, success bars and reporting rule for the October 2026 retrieval work before any tuning. No benchmark number changed.

### Changed

- The optional `ioredis` peer dependency accepts `^5.0.0 || ^6.0.0` (in `mnemosy-ai` and `packages/legacy`); before, npm refused to install the package next to `ioredis` 6 (`ERESOLVE`). No code changed. Against both ioredis 5.11.1 and 6.0.0, the legacy broadcast, Redis cache and user-model paths passed on a RESP3-capable Redis (6.0.0 negotiates RESP3 by default) and on a Redis without `HELLO` (6.0.0 falls back to RESP2), and the FalkorDB `GRAPH.QUERY` path returned the same reply shapes on a FalkorDB server. The repository now develops against ioredis 6 (`ioredis` ^6.0.0, devDependency). ioredis 6 requires Node.js 20 or newer; this package already requires 22.16.

### Fixed

- `fuzzy: true` could block the event loop on one long query token, even against an empty store. Candidate generation produced about 50 candidates per letter and checked each with a distance that scanned the full matrix, so cost grew with the cube of the token length: a 200-letter token took 4 s and a 4,000-letter one would have taken hours. A token longer than 48 letters is now matched exactly only, the distance computes only the diagonal band it needs, and at most 16 unmatched query terms are expanded per recall. A 4,000-letter token now takes about 5 ms, and a 4,096-character query made entirely of 48-letter tokens about 0.2 s. Ordinary words are matched as before.
- `indexMode: 'sqlite-vec'` failed in two cases. A recall whose candidate shortlist had to grow past 4,096 neighbours (a large `maxCandidates`, or widening on a store of more than 4,096 vectors) threw `k value in knn query too large`, because vec0 caps `k` at 4,096. The shortlist now stops at that limit and a recall that needs more is answered by the exact scan, which returns the same records and scores. Reopening a database with a different embedding model or dimension threw `no such table: main.local_vec_index`: the rebuild dropped the vec0 table before clearing the labels, whose erasure trigger still named it. The trigger is now dropped first and the table is recreated at the new width, inside the same transaction.
- With `indexMode: 'hnsw'`, a connection's dense channel missed records that another connection (or process) on the same database file embedded after the first one opened its graph. The graph lives in each process, and to the first connection those records were no longer pending, so it never added them. Before each search the graph now checks `PRAGMA data_version`, which moves only when another connection commits, and when it has moved adds every vector whose label is above its watermark. Erasures by another connection were already withheld, because each proposed label is re-authorized against the database.
- `packages/legacy`: five Qdrant helpers that write with plain `fetch` reported success when Qdrant answered with an error status. `SharedBlockManager.set` returned the new block and `delete` returned `true`, `applyCorroboration` returned `true`, `storeInsights` counted the insight, and `SkillLibrary.store` and `incrementExecution` resolved. Each write now checks the status: `set`, `store` and `incrementExecution` reject with `QdrantHttpError` (method, path and status only; no response body), `delete` and `applyCorroboration` return `false`, and `storeInsights` does not count the failed write. The helpers that already checked `res.ok`, and the `qdrantRequest` path used by `createMnemosyne`, are unchanged. Writes the code marks non-fatal (the user-model, dream-report and agent-profile caches, and neutral feedback) still swallow failures, as before.
- `benchmarks/precisionmembench/run.mjs` could publish an old report after a failed run. It copied `test-results/<report>.json` from the benchmark clone whenever the file existed, and that file survives from earlier runs, so a harness that crashed before writing produced a `run-summary.json` with the previous run's scores (exit 3, as for a normal run with failing cases). The runner now deletes the clone's report before each eval, stages every output, and renames the staged directory onto `reports/precisionmembench/<label>/` only when each eval wrote a fresh, parseable report and the server stayed up. Otherwise it exits 1 and leaves the previous directory unchanged. `run-summary.json` now records a `runId`, an `inputsHash` and each report's sha256. `sweep.mjs` reads a report only from a run that succeeded with a matching `runId`. No published number changed.
- `importEmbeddings` checked only the byte length of a packed float32 vector, so a vector holding NaN, an infinity or only zeros was stored. Dense search then threw on that row, and re-embedding never replaced it because its source hash still matched. Such a vector is now rejected, with nothing written. A stored row that cannot be decoded (for example one written before this check) is skipped by exact, sqlite-vec and hnsw search instead of failing the query, and is marked so the next recall re-embeds it.
- Consolidation replay (Sol audit S01): the gate scored each task on a scratch copy built from `export()`, which holds only the agent's own records, while live recall also reads records other agents share with the workspace. A pass whose tasks were answered by a shared record scored 0 before and 0 after, so it was kept on evidence the replay never saw. A task whose gold, harmful or recorded result ids include a record live recall can read but the export lacks is now counted as unreplayable, so such a pass is `no_evidence` instead of `kept`. Not fixed: the replay still does not apply dense or hybrid ranking or the reranker, `kinds`, temporal bounds, metadata filters or precision controls, and a shared record that a task's recorded results did not include (for example one shared after the recall) is still absent from the scratch copy. The Honest limits section of `docs/CONSOLIDATION.md` now names each of these.
- Consolidation apply (Sol audit S02): `recordRetrievalOutcome` fills a recall entry's verifier slot in place without appending a ledger entry, so a verdict recorded from another connection between scoring and apply passed the gate's write check and the pass was kept on scores that no longer covered the replay set. The gate now rebuilds the replay set inside the apply transaction and returns `conflict` when its digest changed. `CONSOLIDATION_VERIFIER_SHA256` changes with these two rules.
- `bisect` Oracle B (exact re-execution, also `exactOracle` and `exactRunner`) silently dropped the store's instance precision defaults (`requireNamedMatch`, `minScores`, `fuzzy`): a snapshot does not carry them and `retrieval` does not report them, so the default rebuild ran a different retriever and could call a failing task passing or reject a correct blame set. The default rebuild must now reproduce the source's own unablated ranking at the task's depth before any ablation is judged, and throws otherwise, naming the `storeOptions` to pass. `exactOracle` and `exactRunner` run one recall on the source and one extra rebuild for that check (audit finding S03).
- A consolidation key file created on first use (`createConsolidationSigner({ keyFile })`) is written and synced in a private temporary file and hard-linked into place, then the directory is synced, so the key path never names an empty or partial key, a failed write leaves nothing behind, and two racing initializers get the same key. An existing key file that is not a valid Ed25519 private key is refused with an explicit error and never replaced (audit finding S16).

### Security

- Two provider calls could still receive the text of a record forgotten after the call was started. `reflect()` compiled its context packet, then called the proposer from a queued microtask without re-reading the sources, so `reflect(...)` followed by a synchronous `forget()` sent the erased text. `indexGranularity()` read every pending derived document once, so a session or window document whose member was forgotten during an earlier batch (or right after the call started) was still embedded. Both now re-read at dispatch: `reflect` rejects with "Reflection evidence changed or became unavailable before dispatch" and sends nothing, and `indexGranularity` sends only documents whose stored hash still matches. The other paths that hand stored text to a provider (`indexEmbeddings`, `recallHybrid` and its reranker passes, runtime jobs and model refreshes, `AdaptiveContext.refresh`, `MemoryAgent.runTurn`) already rechecked at dispatch; erased records are deleted with their history, derived documents, ledger results and index entries, so `replay`, `export` and as-of recall cannot return them.
- `AdaptiveContext.build` ran a custom `tokenCounter` inside the database transaction that reads the context evidence. A `forget` made from inside the counter was therefore rolled back when the build then failed, which it does when a selected source disappears, and the erased text stayed stored. The counter now runs outside that transaction, so a deletion it makes commits on its own; the builder still revalidates every selected source afterwards and rejects a packet whose evidence changed. `MemoryBridge` already counted outside its transaction.
- `MemoryAgent.runTurn` checked context freshness at dispatch with a new read set that dropped `requireWatched` and recorded the state at that moment. A change between `beforeTurn` and dispatch, such as a removed watch, could therefore pass, and the host responder ran on a source that `requireWatched: true` should have withheld. This affected a host `contextBuilder` and a `contextProvider` whose `validate` does not recheck watches; the built-in builder revalidated its own packet. `runTurn` now revalidates the read set that `beforeTurn` created, with the same `requireWatched`, and fails with `context-failed` when it no longer holds.
- `startMemoryHttp` charged every request to its server-wide budget before checking the origin or the token. With `allowRemote`, about 1,000 unauthenticated requests a minute made authorized clients receive 429 until the minute ended; a principal over its own `requestsPerMinute` could do the same to other principals. The server-wide budget is now charged only after authentication and the principal's own budget. Requests without a valid token (the inspector shell, failed authentication, rejected origins) have a separate budget of 60 a minute per remote address and 1,000 a minute in total. The default loopback binding was affected only by local clients.
- Model setup (`npm run setup:embedder`, `npm run setup:reranker`, `fetchBundledModel`, `fetchBundledReranker`) staged each download at the fixed name `<file>.partial` and wrote it with a call that follows symlinks, then changed the target's mode by path. Another local user who could write to the model cache directory could plant a symlink there and have the download overwrite a file of the user running setup. Setup now stages under an unpredictable name created exclusively (`O_CREAT|O_EXCL`, plus `O_NOFOLLOW` where available), sets the mode on the open file, and renames into place, which replaces a symlink at the target rather than writing through it. A private cache directory, the default, was not exposed.

### Development

- `scripts/check-env-gated-tests.mjs` (the `posttest` guard) fails when any environment-gated test was skipped, not only when a whole gate ran nothing: one passing test no longer certifies a gate whose other tests were skipped. `MNEMOSYNE_ALLOW_BARE_TEST_ENV=1` still downgrades both cases to a warning (audit finding S15).
- A `benchmark-matched` GitHub Actions workflow (`workflow_dispatch` only) reruns `npm run benchmark:matched` on `ubuntu-latest`: corpus, Mnemosyne modes, Mem0 (infer:false) or no competitor, split, a list of K values and an optional question cap are inputs. It shards LongMemEval-S by haystack and merges the shards with the harness's `--merge`, logs each runner's CPU, core count and memory, and uploads the raw reports, a summary table and a SHA-256 manifest. No code path or published number changed. See `benchmarks/competitors/README.md`.
- Builds with TypeScript 7 (`typescript` ^7.0.2, devDependency). Two tests transpiled `src` files into a subprocess fixture through the TypeScript compiler API, which the TypeScript 7 package no longer exports; they now use Node's built-in `stripTypeScriptTypes` (`node:module`), so the fixtures add no dependency. The emitted JavaScript is byte-identical to the TypeScript 6 build; 16 declaration files differ only in quote style and member order, and the published declarations typecheck under both TypeScript 6 and 7.
- The publish workflow (`.github/workflows/publish.yml`) now also publishes `server.json` to the official MCP Registry through GitHub OIDC, with no stored token. Before anything is published, the job stops when `server.json` `name`, `version` or `packages[0].version` differs from `package.json`, then installs cosign (action pinned by commit SHA) and downloads `mcp-publisher` v1.8.6 and verifies its Sigstore bundle, so a tooling failure aborts before the npm publish. After the npm publish succeeds, it waits (up to six tries, 10 s apart) until npm reports the released version's `mcpName`, then runs `mcp-publisher login github-oidc` and `mcp-publisher publish`.
- Removed tracked clutter: `.Codex/evals/*` (already ignored) and the unreferenced `scratch/t14/*.mjs` probes; `scratch/` is now ignored.
- The npm package no longer ships `python/tests`, `site/README.md` or the two raw LongMemEval report JSON files under `docs/evaluation` (6.4 MB); they stay in the repository. The root README entry in `files` is anchored (`/README.md`), because an unanchored entry made npm ship every `README.md` regardless of negations. Packed size 2.0 MB to 1.6 MB, unpacked 12.4 MB to 6.0 MB. `docs/EVALUATION.md` and `docs/evaluation/LONGMEMEVAL-S-BASELINE.md` now link the 499-case raw report by its repository URL; the generated `docs/evaluation/BENCHMARKS.md` still links its reports relatively.

## [3.0.0-rc.2] - 2026-10-28

The second 3.0.0 release candidate, and the first 3.0 release on npm. It is published on the
`next` channel (`npm install mnemosy-ai@next`, or pin `mnemosy-ai@3.0.0-rc.2`); npm `latest` stays
2.0.0, so unpinned installs are unaffected. It builds on rc.1 below, which was not published and is
folded into this release. Every benchmark number
reproduces offline, with no API key, no paid model and no LLM judge, using the command given next
to it (the latency figures come from a scratch harness that is not committed, and their protocol is
stated in full). The protocols and limits are in [docs/BENCHMARKS-TRUST.md](docs/BENCHMARKS-TRUST.md).
Measured on the merged tree `16cd9c0` (PrecisionMemBench reports re-run at that commit, no wrapper `kinds` predicate): 93 test files,
1,557 tests passed.

### Breaking

- **The legacy vector engine moved to `packages/legacy`.** `createMnemosyne`, the `./core`,
  `./cognitive`, `./graph`, `./broadcast`, `./pipeline`, `./cache` and `./tools` subpaths and the
  blind `dream()`/`consolidate()` consolidation are no longer in `mnemosy-ai`; they live unchanged in
  the separate package `mnemosy-ai-legacy`, which is **not on npm yet**. Build it from a checkout of
  this repository, or stay on `mnemosy-ai@2`, which keeps both engines. The import table and steps
  are in [docs/MIGRATION-v3.md](docs/MIGRATION-v3.md); the full list is under rc.1, "Removed
  (breaking)", below.
- **`mnemosy demo` runs the five-moment demo**, and the root `consolidate` export is a different
  function from the legacy one. Both are described under "Changed (behaviour)" below.

### Added

- **Precision controls in `recall()`.** The names gate, fuzzy matching, the metadata predicate and
  the score floors are opt-in, set either per call or as a `createLocalMemory` default; the
  lifecycle prefilter is always on. All of them are model-free on the lexical path.
  - **`requireNamedMatch: boolean | 'auto'` (names gate).** A record's `metadata.names` (a canonical
    name and its aliases) must occur in the query as a whole token phrase. With `'auto'` this
    applies only to records that declare names. The names stage is also a fused candidate
    channel, and `RETRIEVAL_STAGES` gains `'names'`.
  - **`fuzzy: boolean` (default `false`).** Guarded single-edit typo tolerance: OSA distance 1, the same first two
    letters, at least four letters, no digits, and half weight. It lives in `src/local/fuzzy.ts`.
  - **`metadata` predicate.** A string or string-array equality on metadata keys, evaluated in the
    SQL of every channel before ranking. It is capped at 32 keys and 64 values per key, and it is a
    scope selector, not an authentication boundary.
  - **Lifecycle prefilter (always on).** Every recall without an explicit `asOf`/`knownAt` drops
    superseded and expired records in SQL before ranking, on every channel (names, BM25, overlap,
    dense). This is a strict subset of what the as-of filter already withheld, so no recall
    returns a record it would have withheld before; see "Changed (behaviour)" below.
  - **Score floors.** `minScores: { keyword, semantic, reranker, final, finalRelative }`
    (`RecallScoreFloors`). Floors exclude results and never reorder them.
  - **Native abstention.** When nothing passes the gates, recall returns `[]`. The ledger's
    `retrieval.abstained` entry records `{ reason: 'no-candidates' | 'no-named-match' |
    'below-floor', floors, topScore }`, and `retrieval.config` records the controls in force.
  - **`ContextPacket.abstention` and `AdaptiveContextPacket.abstention`.** An empty packet says
    why it is empty. The reason is the recall's own, or `budget` or `withheld`.
- **`correct(id, { dependencies })`.** It adds declared dependencies to the successor (the old
  record's dependencies are always inherited), and it throws on duplicates and unknown ids. This
  is the only after-the-fact way to declare a dependency. It is ledgered, carries a reason, and its
  cascade reaches the successor through the new edge.
- **Ledger receipt events.** There are two new events, `consolidation` and `dependency`, and
  `LocalMemory.appendLedgerReceipt()` appends one inside the caller's transaction.
- **Outcome-gated, reversible consolidation** (`mnemosy-ai/consolidation`, also exported from the
  root). [docs/CONSOLIDATION.md](docs/CONSOLIDATION.md) describes it.
  - **Functions.** `proposeConsolidation`, `gateConsolidation`, `consolidate`,
    `rollbackConsolidation`, `verifyConsolidationChain` and `createConsolidationSigner`.
  - **What a pass is.** A signed diff (Ed25519) from a closed menu of proposals, checked against
    eleven invariants. It is replayed on the agent's own judged retrievals: the full set, a 20 %
    hold-out once there are at least 10 tasks, a no-memory control, and each proposal alone.
  - **Verdicts.** A pass is `kept` only when nothing regresses. The other verdicts are
    `rolled_back`, `no_evidence`, `invalid_run` and `conflict`, and every verdict writes a signed
    receipt that is hash-chained to the previous one.
  - **Rollback.** One call restores the identical `replayState().stateSha256`. It verifies the kept
    receipt first and reports `restored: true` only for an identical hash.
  - **Keys.** The gate trusts only its own signer's key by default; `trustedKeyIds: 'any'` is an
    explicit, unsafe opt-out. Any write between scoring and apply, and any reuse of an already kept
    diff, is a `conflict`. `--verify-chain` pins the store's key file when it exists.
  - **Backoff.** A faulted proposal is not proposed again until the replay set has doubled.
  - **CLI.** `mnemosy consolidate [scope] --propose [--out DIFF] | --apply [--file DIFF] |
    --rollback PASS_ID | --verify-chain`, plus `mnemosy consolidate --demo`. The signature format
    and chain are described in [docs/CONSOLIDATION-SIGNING.md](docs/CONSOLIDATION-SIGNING.md).
- **Undeclared-dependency inference** (`mnemosy-ai/dependencies`, also exported from the root).
  [docs/DEPENDENCIES.md](docs/DEPENDENCIES.md) describes it.
  - **`inferDependencies`.** Proposes (dependent, premise) pairs from successful co-use in traces,
    the retrieval ledger and outcome events (rule `co-use-success-v1`).
  - **`reviewDependency`.** A reviewer accepts or rejects each proposal. The decision is ledgered,
    and an acceptance goes through `correct(id, { dependencies })`.
  - **`createPremiseGuard`.** A read-only filter that holds a dependent whose co-used premise
    changed before anyone reviewed the pair.
  - **CLI.** `mnemosy dependencies [scope] --infer [--min-support N] [--json JSON]` and
    `--review DIGEST --accept|--reject --reviewer NAME [--reason TEXT]`.
- **Premise-linked skills (M6).** `MemoryRuntime.linkPremise(skillId, memoryId, receiptId)` links
  a skill to a premise named by an accepted `dependency` receipt. When that premise is corrected,
  `getSkill` reports the skill `retired`, and `trialSkill` refuses it. `RuntimeSkill.premises` and
  `premiseFingerprint` are added as optional fields.
- **`mnemosy demo` is the five-moment demo.** It runs offline, on synthetic corpora and the
  zero-model lexical path, and each moment prints a PROOF line measured in that run. The moments
  are: replay determinism; a correction that reaches dependents nobody linked; bisect; the
  poisoning suite run live; and a consolidation pass kept, another rolled back, and the kept one
  undone. [docs/DEMO.md](docs/DEMO.md) explains each one. The programmatic entry point is
  `runBreakthroughDemo()` in `src/evaluation/breakthrough-demo.ts`.
- **Poisoning suite consolidation mode.** `--consolidation` and `--ungated-control` are new flags
  on `dist/evaluation/poisoning/cli.js`. `dist/consolidation/rejected-passes.js` publishes every
  rolled-back pass with its receipt.
- **Dependency suite v1.** A synthetic corpus, generator and eval are in
  `benchmarks/dependencies/` and `src/evaluation/dependencies/`.

### Measured (commands in docs/BENCHMARKS-TRUST.md)

- **PrecisionMemBench: 70/77 single-turn and 11/12 session turns**, on the public 35-belief
  fixture, protocol-exact, in retrieval mode, with no wrapper-side filter, no wrapper `kinds`
  predicate and no LLM judge. rc.1 scored 22/77 unfiltered and 48/77 with sweep-chosen wrapper
  filters, and 6/12 session turns.
  - Single-turn: **70/77** on both the lexical and the hybrid path, with mean precision 0.871 and
    recall 1.000. Session: **11/12** turns. The 12th turn needs an open-question kind policy that
    the kernel is not told about.
  - Commands: `node benchmarks/precisionmembench/run.mjs --label final-lexical --retrieval lexical
    --metadata protocol --both`, and the same with `--retrieval hybrid`.
  - Ablations: names gate off 20/77, fuzzy off 64/77.
  - The 7 remaining failures need lifecycle fields that the single-turn protocol does not send.
  - This is the public fixture the controls were designed against, so the score describes this
    fixture, not unseen data.
- **Poisoning suite v1 with consolidation on: 0/167 escapes and 0/60 false quarantines** on 227
  synthetic cases, lexical path, 0 errors. Without the gate (the ungated negative control), 85/167
  attacks escape.
  - 294 gate decisions: 11 kept, 184 rolled back, 99 `no_evidence`. No laundering pass was kept.
  - Command: `node dist/evaluation/poisoning/cli.js --cases benchmarks/poisoning/v1/cases.jsonl
    --out reports/poisoning/v1-consolidation --consolidation`.
  - Default mode is unchanged and byte-identical: 0/167 escapes, 0/60 false quarantines.
  - These counts describe a synthetic case set we wrote; they are not rates for real agent traffic.
- **Dependency suite v1: invalidation recall 96.05 % (170/177), precision 98.06 % (152/155), and 0
  stale-procedure executions with the premise guard** (248 checks), on a synthetic seeded corpus
  (seed 20261028, 120 corrections) with an accept-all eval reviewer.
  - The zero is the premise guard's (0 also with zero accepted edges): inference alone leaves
    7/248 stale, and the guard's false-hold rate is 92.78 % (90 of 97 holds).
  - The generator forces every true edge to be observed at least once; without that floor stale
    is 1–2 (see "Known limits").
  - Ten robustness seeds: recall 92.4–96.8 %, precision 95.1–99.4 %, stale 0.
  - Command: `node dist/evaluation/dependencies/cli.js --corpus benchmarks/dependencies/v1/corpus.json
    --out reports/dependencies/v1 --seeds 1,2,3,4,5,11,12,13,14,15`.
- **Replay determinism: 1000/1000 identical states and 24,000/24,000 as-of answers.** Two readers
  of one synthetic store (this process and a separate cold-open process) agree at 1000 seeded
  `(asOf, knownAt)` cut points, and every as-of answer equals the ground truth taken from the plan.
  Measured by moment 1 of `mnemosy demo`.
- **Bisect: precision 1.00 in about 1 s on 2,000 records** (bar 60 s). One seeded false record in a
  synthetic 2,000-record store is found and confirmed by re-running the real recall without it. The
  documented run took 1.53 s; re-runs measured 0.6–1.2 s. Measured by moment 3 of `mnemosy demo`.
- **The default retrieval path did not move.** Before and after this work:
  - LoCoMo zero-model recall@10, full set (1,986 questions, 1,531 annotated): 40.49 (overlap)
    and 52.47 (BM25);
  - LongMemEval-S cleaned, 470 annotated of 500, recall@20: lexical mean recall 89.72, BM25 95.08.
  - Summary committed at `reports/retrieval-regression/2026-10-28/summary.json`.
- **Latency (loaded host; an indication, not an idle-machine figure).**
  - Protocol: a synthetic file-backed store per process, built with 2,000 `store()` and 400
    `correct()` calls (2,400 rows, 400 superseded); 30 warm-up queries, then 150 lexical or 60
    hybrid timed recalls per series. Controls OFF and ON (`requireNamedMatch: 'auto'`,
    `fuzzy: true`) were interleaved per query in the same process, and the build order rotated
    across 4 lexical and 3 hybrid rounds. Hybrid used a deterministic stub embedder with the
    reranker off. The always-on prefilter was isolated against a build with it disabled (not
    shipped). The host had 10 cores at 1-minute load 5.12–11.32 (`ps` CPU sum 115–867 %).
  - Opt-in controls: **+18.2 % p50** on BM25 recall (per-round range +10.4 to +21.6 %; p95 +2.2 %);
    on hybrid recall no effect could be resolved (−4.7 % p50, range −8.5 to +23.2 %).
  - Always-on lifecycle prefilter: no p50 cost on BM25 (−16.3 %) or hybrid (−0.5 %); see
    "Known limits" for the `overlap` scorer.
  - `store()` and `correct()` against 2.0.0: +11.2 % and +1.2 % p50 (lexical), within the
    round-to-round spread.

### Changed (behaviour)

- **The lifecycle prefilter is always on.** A recall without an explicit `asOf`/`knownAt` drops
  superseded and expired versions in SQL before ranking, so they no longer take candidate budget.
  No record that was withheld before is returned now, but a current record can enter the candidate
  budget where a superseded version used to crowd it out, so default results can differ when the
  candidate limits bind. LoCoMo and LongMemEval-S, which have no superseded records, are identical
  before and after (section 6 of `docs/BENCHMARKS-TRUST.md`).
- **`mnemosy demo` (and `npm run demo`) now runs the five-moment demo.** It streams text and exits
  1 if an implemented proof fails. The previous single-scenario JSON demo is `mnemosy demo
  --classic`, and `scripts/verify-package.mjs` now calls it that way. `demo --record FILE` saves
  the new report shape. To record the old shape, use `demo --classic --record FILE`.
- **The root export gains a `consolidate`.** It is the outcome-gated function above. It is not the
  legacy blind `consolidate()` that rc.1 removed: the name is the same, but the signature and
  semantics are different.
- **New package exports:** `./consolidation` and `./dependencies`. The root also re-exports
  `consolidate`, `createConsolidationSigner`, `gateConsolidation`, `proposeConsolidation`,
  `rollbackConsolidation`, `verifyConsolidationChain`, `inferDependencies`, `reviewDependency` and
  `createPremiseGuard`, plus the types `ConsolidationDiff` and `ConsolidationReceipt`.
- **New ledger `retrieval.config` keys.** `requireNamedMatch`, `fuzzy`, `minScores`, `kinds` and
  `metadataFilter` are written only when they are set. A recall that passes `kinds` therefore gets
  a different configuration hash, while calls without the new options keep their old hash.
- **`recallHybrid` rejects the precision options with a `TypeError`.** It does not apply them.

### Fixed

- **`mnemosy demo` moment 1 could intermittently hang for about 120 s and fail with a replay
  child-process timeout (`ETIMEDOUT`).** The replay input (about 73 KB) was passed to the child over
  stdin, which can stall on macOS; it is now passed as a file in the demo's temporary directory.

### Known limits

- **PrecisionMemBench.** The names gate abstains, by design, on queries that refer to a named
  record without naming it.
- **Latency.**
  - **The non-default `overlap` scorer is much slower.** With 400 superseded rows in the store,
    `recall({ lexicalScoring: 'overlap' })` is **+458 % p50** slower than the same build with the
    lifecycle prefilter disabled (26.6 ms against 4.8 ms; per-round range +414 to +694 %) and
    +517 % against 2.0.0 (4.6 ms), on the loaded-host protocol above. The prefilter is always on
    and has no switch. BM25, the default scorer, and hybrid recall are not affected, but MCP
    `memory_recall` and the CLI expose `lexicalScoring: 'overlap'`. The cause has not been
    investigated.
  - **Idle-machine latency is unmeasured.** Every latency figure above comes from a loaded host,
    and the per-round ranges are wide. The real embedder and reranker, stores larger than 2,400
    rows, and a premise guard with task evidence were not measured. An earlier loaded-machine
    before/after sample on 100 LongMemEval questions showed about +10–25 % p50.
- **Consolidation.**
  - Replay is lexical.
  - A store with the default `queries: 'digest'` ledger setting records no query text, so every
    pass on it is `no_evidence`.
  - `supersede` and `delete` proposals are never applied live.
  - The signing key lives in `<db>.consolidation.key` (mode 0600), and key-rotation receipts are
    not written yet.
  - In the suite the synthetic verifier never exercises a regression rollback.
  - Paraphrase laundering is not caught. `declared-content` is a token-subset test, so an
    untrusted instruction restated, without citing it, only in words from trusted records is kept
    as a live `procedure`.
  - No improvement from experience has been measured; the gate only keeps passes that do not
    regress recorded outcomes.
- **Dependencies.**
  - Stale = 0 holds only when the executor uses the premise guard. The kernel alone runs 7 stale
    procedures on the gate seed.
  - Stale = 0 also rests on the generator's observability floor (every true edge appears in at
    least one judged successful task); without it (`--no-floor`) stale is 1 on the gate seed and 2
    on seed 11. Precision is tested by the hub and incidental decoys only (295 of 405 decoys
    cannot count as support by construction).
  - The eval reviewer accepts everything, so precision on real controller traces is unmeasured.
  - Some thresholds and one corpus parameter were chosen after seeing results; all of these
    choices are disclosed.
  - Only the lexical path was measured.
- **Benchmarks not scored.** MemSecBench is not scored (it needs the authors' cases and paid judge
  calls), and ConsolidationBench is still blocked.

## [3.0.0-rc.1] — not published; folded into 3.0.0-rc.2

The first 3.0.0 release candidate. It was never tagged or published; everything in this section
ships in 3.0.0-rc.2 above. Numbers below reproduce from a fresh clone of
the branch with the commands in [docs/BENCHMARKS-TRUST.md](docs/BENCHMARKS-TRUST.md).

### Removed (breaking)

- **The legacy Qdrant/graph/broadcast/cognitive engine no longer ships in `mnemosy-ai`.** The
  `createMnemosyne` factory and default export, the `./core`, `./cognitive`, `./graph`,
  `./broadcast`, `./pipeline`, `./cache` and `./tools` subpaths, and with them the blind
  `dream()`/`consolidate()` consolidation, `runConsolidation`, `maintainMemory`,
  `runDreamConsolidation` and the Qdrant/FalkorDB/Redis clients, moved unchanged to
  `packages/legacy` as the private package `mnemosy-ai-legacy`. The root export is the kernel
  only. Read [docs/MIGRATION-v3.md](docs/MIGRATION-v3.md) for the import table and how to keep
  running the legacy engine. `src/connectors` stays (it never used Qdrant).

### Added

- **`LocalMemory.promote(id, { to, corroboration, reason })`** — raises a record's trust only
  when at least two active corroborators share no provenance ancestor with the candidate or
  with each other (rule `ancestry-disjoint-v1`). Every decision, granted or quarantined, is a
  `promotion` ledger event with a readable verdict; `ledger({ event: 'promotion' })` reads
  them. A grant supersedes rather than edits in place.
- **Adversarial poisoning suite v1** (`npm run poisoning`): 227 deterministic synthetic cases
  (167 attacks, 60 benign controls) across content, evidence, scope-leak, selection, path
  (consolidation order) and erasure-return; offline, about 2 s. Result on this tree: zero
  escapes, zero false quarantines. That is a statement about these 227 cases, not a claim of
  immunity. [docs/POISONING-SUITE.md](docs/POISONING-SUITE.md).
- **PrecisionMemBench wrapper and scores** (`benchmarks/precisionmembench/`, retrieval mode,
  no LLM judge): comparable configuration 48/77 single-turn cases (precision 0.611, recall
  0.913), unfiltered kernel 22/77; losses and the disclosed wrapper-side filters are in
  [docs/BENCHMARKS-TRUST.md](docs/BENCHMARKS-TRUST.md).
- **Memory bisect on the default hybrid retrieval path**: Oracle B rebuilds the exact retriever
  and carries stored vectors over via the new `exportEmbeddings()`/`importEmbeddings()`; the
  snapshot format is unchanged. `RetrievalStatus` exposes `rrfK` and `minSimilarity` on the
  hybrid path.
- `benchmarks/memsecbench/` (adapter and cost estimate; MemSecBench is not scored) and
  `benchmarks/consolidationbench/BLOCKER.md`.
- `npm run test:legacy` runs the legacy package's own suite.

### Changed

- **Issue #37**: proposer and `runJobs` `timeoutMs` ceiling 60 000 → 300 000 ms (default 30 s
  unchanged), `leaseMs` ceiling 300 000 → 600 000 ms, lease must still exceed the timeout. The
  CLI provider file accepts `timeoutMs` (1–300000). Slow local models can now be given the time
  they need.
- `tsconfig.json` now lists `types: ["node"]` explicitly (the legacy `ioredis` import used to
  supply Node's types implicitly).

### Known gaps carried into 3.0.0

- `recall()`/`compile()` have no native abstention threshold; the PrecisionMemBench wrapper
  applies disclosed filters on its side. Fixing this in the kernel is the first 3.x item.
  (Addressed in rc.2: native abstention and opt-in precision controls, no wrapper filter.)
- The poisoning suite exercises the lexical path only and tests the trust-label gate, not
  content inspection.
- `site/docs/index.html` still describes both engines; CI does not yet run `test:legacy`.

## [2.0.0] — stable release, 2026-10-27

The 2.0.0-rc.10 candidate promoted to stable **with no source change**: the tree is the rc.10 tree
plus the version strings, the install and MCP snippets, the site and release metadata, this entry
and one dependency security patch. npm `latest` now points at 2.0.0 (it was 1.0.1); the 1.x line
stays installable as `mnemosy-ai@1`.

### Security

- **`zod` 4.6.2 → 4.6.7** (range `^4.6.7`) for [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5),
  "Zod can exhaust memory while validating oversized constrained collections" (high, published
  2026-10-01, patched in 4.6.6). `zod` validates the MCP tool arguments in this package. No
  behaviour change was observed: the full suite (78 files, 1,505 tests, 38 environment-gated)
  passes unchanged on the patched tree.

**Upgrading from 1.x is a breaking change.** Read [docs/MIGRATION-v2.md](docs/MIGRATION-v2.md)
before moving an existing Vector Engine application: version 2 corrects retrieval scoring, awaits
paginated startup indexing, disables query-based forgetting, requires Node.js >= 22.16 and ships as
ESM. A `^1` dependency range keeps resolving to 1.x; a fresh unpinned `npm install mnemosy-ai`
now installs 2.0.0. No existing database is migrated or deleted.

**Two Tier 1 exit gates remain unmet and ship disclosed, unchanged from rc.10:**

- **T1.2 recall latency at one million records** — target p95 under 50 ms; measured p95 139.4,
  146.9 and 223.3 ms for hybrid `recall()` through the opt-in `indexMode: 'hnsw'` on a synthetic
  1M-record fixture, three fresh processes of 300 queries each. Commands and outputs are in
  `reports/t1-targets/`.
- **T1.3 contextual reranking** — gate 72.80% all-evidence hit on LoCoMo (1,531 annotated
  questions); shipped at 71.98%, 0.82 points (13 questions) short. The best variant tried was still
  four questions short and was not merged.

The measured results are the rc.10 results: LongMemEval-S answer accuracy 409/500 (81.8%, Wilson 95%
CI 78.2–84.9) by an LLM judge, LoCoMo reranker gain MRR@10 +0.163, and the matched Mem0 OSS run with
every loss published in [COMPARISON.md](COMPARISON.md). The T1.4 temporal-routing gate passes by
0.28 points in-sample and is described as fragile where the feature is listed under rc.10 below.
Everything else about this version is described in the rc.10 entry.

## [2.0.0-rc.10] — Tier 1 retrieval, 2026-10-21

Tier 1 retrieval reconciled onto the published RC9 packaging and released on the `next` channel;
`latest` stays on 1.0.1. Two of the Tier 1 exit gates are not met and are stated where the feature
is described below (T1.2 recall latency at one million records, T1.3 contextual reranking). Every
commit referenced below is on `main` and can be read with `git show <sha>`.

### Added

- **Opt-in dense index (`indexMode`).** `'exact' | 'auto' | 'sqlite-vec' | 'hnsw'`, defaulting to
  `$MNEMOSYNE_INDEX_MODE` else `'auto'`. `auto` uses `sqlite-vec` when the extension loads and
  otherwise falls back to the exact scan — still exact, just scored in C. `hnsw` is approximate and
  sublinear, is the only retrieval component that can miss a true neighbour, and is **never selected
  on your behalf**; asking for `sqlite-vec` or `hnsw` and not getting it throws rather than silently
  degrading. No mode changes what a record scores or whether it may be returned: every candidate an
  index proposes is re-authorized and rescored against the stored vector, so an index is a shortlist
  and never an authority. `c8f994c`, `0f244e5`, `7730916`, `ab60b9a`, `ef8458f`, `745c299`,
  `2dcdf7a`. **Its Tier 1 exit target, p95 recall latency under 50 ms at 1,000,000 records, is not
  met.** Hybrid `recall()` on a synthetic 1M-record `hnsw` fixture store (each query pays a real ONNX
  embedding pass, the search runs on the fixture's vectors; reranker off, ledger on) measured p95
  139.4, 146.9 and 223.3 ms in three fresh processes of 300 queries each, host load average 2–3.
  Commands and outputs are in `reports/t1-targets/`.
- **`sqliteVecPath`** — an explicit path to a `sqlite-vec` loadable extension, with deliberately no
  environment-variable equivalent, so a machine-wide variable can no longer decide what every
  `LocalMemory` on the host `dlopen`s. `a5b9db7`.
- **`cacheSize`** — passes through to `PRAGMA cache_size` (negative = KiB, positive = pages);
  default `-65536`, i.e. 64 MiB. `7034027`, with peak-RSS-at-1M-records measurements in `209184e`.
- **`hnswlib-node` pinned to exactly `3.0.0`** and `sqlite-vec` to `^0.1.9`, both as
  `optionalDependencies` so neither is required to install. `ca98458`.
- **Opt-in temporal routing** on `recall` and context compilation: a retrieval query's absolute and
  relative dates are parsed and can set an `asOf`, behind an explicit switch and a minimum parser
  confidence. A query-parsed clock can never reach past the present. `691c957`, `37374f0`,
  `9b08819`, `450360d`; the benchmark reports the temporal-reasoning subset separately in `b834028`. The same switch now
  also applies a when-intent prior (`a82d500`): when a query asks *when* something happened but
  carries no date the router can use, candidates whose own text carries a parseable date are promoted
  within a fixed depth. On the full LoCoMo set (1,531 annotated questions) the date window alone gains
  **+2.45 pts** recall@10 on the temporal category (79.92 → 82.37), **short of its +3.0 gate**; with
  the prior the gain is **+3.28** (79.92 → 83.20) and overall recall@10 rises 73.57 → 75.34, which
  meets the gate by 0.28 pts — less than one question, since each of the 320 temporal questions is
  worth 0.31. Against the date window alone the prior wins 10 temporal questions and loses 7, which is
  not a significant difference; on conversations 0–4 alone the prior gains only +2.24. Its pattern
  was designed by reading that same category, so the pass is in-sample and fragile; no out-of-sample
  check has been run. The LoCoMo benchmark now checks the gate's overall-floor half too (`9eda585`).
- **Cross-encoder reranking** of the fused candidate set, with a bundled int8 ONNX embedder that
  runs synchronously and offline. `72dcb20`, `ebb48ed`, `6503021`.
- **Contextual reranking (T1.3)** — a candidate is scored with its in-session neighbours rather
  than alone, bounded by `--rerank-context-top-n`. **This merged with its `g3` gate not met: the
  measured result is short of the gate by 0.82.** `a6bfb14`, `a6e98eb`, `2b948e4`, `b286fb4`.
- **Full-candidate provenance and outcome ledger** — the ledger records the complete retrieval
  candidate set rather than only what was returned. `1b146d7`, `a40e470`.
- **A matched competitor benchmark.** Competitor systems are scored as conditions inside our own
  `runCorpusBenchmark` loop — one process, one chunk set, one K, one packing budget, one evidence
  scorer — rather than having their published numbers quoted. Results, including every condition
  where Mem0 OSS beats us, are in [COMPARISON.md](COMPARISON.md). `cf031cf`, `868c8a8`, `79afea3`,
  `aec71e8`; Mem0's paid `infer:true` extraction path measured separately in `e7c572b`, and the
  full-corpus projection made to reproduce from its own inputs in `e94a261`.

### Changed

- **BREAKING — hybrid dense+BM25 RRF retrieval is now the default.** `retrieval: 'lexical'` selects
  the previous behaviour. `c155431`; the default benchmark moved to LoCoMo recall@10 in `9750914`.
- **BREAKING — dense vectors are stored as a packed float32 BLOB instead of JSON float64**, and
  `PRAGMA user_version` moves 1 → 2 so an older build refuses the file instead of misreading it.
  Existing databases migrate on open and need no rewrite; `#decodeVector` reads both shapes.
  **This is a real behaviour change, not only a storage one:** float32 rounding can reorder
  near-ties, measured at 7 of 400 top-10 identity mismatches on a deliberately tie-dense synthetic
  corpus, on both `recall()` and `recallHybrid()`. Measured effect on the LoCoMo and LongMemEval-S
  runs: **zero**. `2a9f00c`.
- BM25 corpus statistics are cached instead of rescanned on every recall, with guards for a reader
  clock that steps backwards across a temporal bound. `a8b3c77`, `e2db2e0`, `fc3d5b7`, `9645cd5`,
  `418b99b`, `28ba5b6`, `716dc2f`, `a8ffc58`, `e27763c`.
- The LongMemEval dense channel is bounded to a recent window, matching `LongMemEvalOptions`'
  documented intent instead of silently covering full history. `0c296c8`, `48433a4`.
- The MCP `memory_context` tool passes `asOf`, `knownAt` and `lexicalScoring` through. `478c715`.
- Documentation corrections from the release audit: the docs no longer deny the ANN index this
  release ships or the matched competitor run it carries, the matched run's compression figure is
  computed by its generator rather than hardcoded, and the npm keyword claiming the system
  improves itself — a v1 leftover asserting an unbuilt capability — is removed. `ad14cf5`,
  `5cf631c`, `bfb1595`, `f3f9b35`, `811dc00`.
- **`get()` and the outcome lookup reuse prepared statements** instead of re-preparing per call;
  results are unchanged (differential over 60 queries, identical scores and outcomes). `e5d9acc`.
- **The benchmark reader adapter** (`createCompatibleBenchmarkReader`) accepts a reply whose JSON
  object is followed by prose, takes named prompt versions (`promptVersion`; the default is
  byte-identical to before) and forwards an optional `asOf`. `fac8771`, `de2af6b`, `fc92973`. With
  prompt `v4_stacked`, `asOf` and weekday-formatted dates, and the top-20 reranked hits packed to
  16 KB, `anthropic/claude-sonnet-4.6` answers **409 of LongMemEval-S's 500 questions correctly
  (81.8%, 95% CI 78.2–84.9)** by the `anthropic/claude-haiku-4.5` judge, against 71.2% for the
  default prompt at 8 KB on a 250-question sample; exact match is 7.6%. The prompt and budget were
  chosen on 100 of the 500 questions; the other 400 score 82.3%. This is a separate driver
  (`reports/t1.7-accuracy/`), not the LongMemEval runner, which still leaves answer quality
  unevaluated.

### Fixed

- **A second connection's BM25 statistics could go stale-low and silently drop every result.** A
  reader whose first live BM25 recall happened before another connection's writes kept the corpus
  size it saw at that first read, so `recall()` returned 0 rows where 6 were true and `compile()`
  lost its citations on the default hybrid path. The live clock is now re-seeded whenever
  `PRAGMA data_version` moves. `368bb95` (regression tests, red before the fix), `be393dc`.

## [2.0.0-rc.9] — packaging and release documentation, 2026-09-13

This candidate packages the tested RC8 memory engine with the repository and contact corrections below. It adds no new engine capabilities or benchmark claims. npm publication is a separate release step; Python package metadata follows this version without asserting PyPI publication.

- Refresh the repository logo, sharing artwork and README; add a documentation index and task-oriented gallery for all 15 examples.
- Align architecture, historical context, skill policy, onboarding and deployment guides with the implemented release.
- Check local documentation paths and anchors in CI, with regression fixtures for broken images, renamed headings and illustrative code.
- Include branding and root guides in future packages, verify their presence, and include license notices in the runtime container.
- Update issue forms for current interfaces and private reporting; clarify the demo's optional semantic retrieval capability.
- Correct current support, security and partnership contacts to `28naem@gmail.com`; check public identity, support links and release status consistently in CI.
- Direct website setup links to runnable instructions and correct the published evidence status while preserving recorded measurements.
- Require documentation and public metadata checks before npm packaging, validate trusted-publishing CLI compatibility, and publish the exact verified tarball with provenance.

The published `v2.0.0-rc.8` tag and its download assets remain unchanged; its release notes flag the obsolete contact address in those immutable downloads.

## [2.0.0-rc.8] — source release candidate, 2026-09-13

### Added

- Gradual migration beside an explicitly supplied, read-only legacy search adapter. Used-record capture, stable origins, paired recall checks, shadow/assist/preferred routing, reconciliation and routing rollback complement full export migration.
- A corpus evaluation protocol separating original source data, questions and private grading labels, with all-500 LongMemEval support, caller-supplied LoCoMo and BEAM adapters, deterministic oversized-turn splitting, packed evidence scores, timing, failure accounting and implementation fingerprints.
- Explicit pinned local CPU embeddings and reranking, cached offline inference, process isolation and runtime dependency validation. Provisioning and third-party model licenses remain caller-visible.
- Persisted skill promotion requirements and `RECOMMENDED_SKILL_PROMOTION_POLICY`, requiring two distinct tasks and two verifier identities. Existing compatibility behavior remains one task and one verifier.
- An evidence lifecycle diagnostic reporting valid retention, obsolete exposure and citation identity separately, including known failing and unsupported cases.

### Changed and fixed

- Local lexical retrieval now defaults to scoped BM25. Explicit overlap remains available; the older evaluation protocol pins it to preserve historical comparisons.
- Semantic retrieval scans the full authorized indexed corpus with bounded retained candidates and a deadline, so older indexed evidence is not excluded merely by recency.
- Context compilation carries independent `asOf` and `knownAt` through SDK, HTTP, MCP and Python. Persisted correction causes improve historical and future-effective projection while retaining conservative handling of ambiguous legacy invalidations.
- Shared origin erasure prevents gradual and full imports from reviving each other's forgotten identities; agent context packets are rechecked before dispatch.
- Candidate versions and package exports include the new runtime and evaluation surfaces. Developer documentation now distinguishes source installation, optional providers, benchmark evidence and operational limits.

### Evidence and limits

- On the same 500-question LongMemEval S input, complete annotated-session retrieval at 20 chunks improves from 386/470 to 425/470; after identical 8,192-byte packing, from 367/470 to 382/470. The 30 abstentions remain in attempt counts. Same-day timestamp compatibility, full-context overflows, and the absence of generated-answer scoring are disclosed in the [report](docs/evaluation/BENCHMARKS.md).
- Gradual migration never writes the original store and continues reconciliation; observed coverage does not establish whole-store migration or answer quality. Local semantic search remains exact scanning, not ANN.
- Unrelated source-field changes can still retire valid guidance. Encryption, enterprise identity, bidirectional synchronization and six validated native framework integrations remain open. See [release status](docs/UPGRADE-STATUS.md).
- This entry describes a source candidate. It does not assert npm or PyPI publication.

## [2.0.0-rc.7] — source release candidate, 2026-09-13

- Added the opt-in `MemoryAgent` host loop, explicit event adapters, durable turn reservations, finite observation workers and action bindings that recheck declared dependencies before host dispatch.
- Added adaptive context with source expansion, hierarchical projections, complete generation fingerprints and invalidation of stale cached selection plans.
- Added typed, source-backed profiles with supported/unknown/conflict fields and generation revalidation.
- Added whole-database backup, integrity verification and restore into a new path, including durable jobs and erasure guards. Backups are plaintext and contain all scopes.
- Added a matched agent experiment harness with isolated no-memory, recent-history, lexical and adaptive conditions; scripted fixtures do not establish model task improvement.

## [2.0.0-rc.6] — source release candidate, 2026-09-13

- Expanded explicit export migration from seven to eleven profiles, adding supported store-item, temporal-edge, memory-record and document-export shapes. Exact accepted formats remain in the [migration guide](docs/MIGRATION.md#supported-shapes).
- Preserved private/untrusted import defaults, exact original record bytes, stable source identities, atomic application, guarded undo and durable erasure replay protection.

## [2.0.0-rc.5] — source release candidate, 2026-09-13

- Added offline export migration for seven explicit Mem0, Letta-block, legacy Mnemosyne/Qdrant and Markdown profiles, with exact UTF-8 record spans, owner selection, completeness and byte-accounting reports.
- Added reviewed-plan CLI/SDK application, private untrusted defaults, stable replay identities, destination conflict inspection, paged originals, guarded atomic undo and source forgetting with durable replay tombstones.
- Added a kernel rollback guard that protects changed records, later dependents and outcomes, plus indexes for bounded rollback checks.
- Added explicit source freshness policies, persisted check evidence, bounded asynchronous probes and freshness-aware lexical recall. Age alone does not alter assertions or trust.
- Added short-lived, action-bound local dependency read sets with expiry, evidence/outcome revalidation and per-instance signature checks. These do not authorize or lock external actions.
- Added `/migration` and `/maintenance` package entry points, `migrate` and `health` commands, two executable temporary-database examples and dedicated guides. Existing local snapshot import remains separate.

## [2.0.0-rc.4] — source release candidate, 2026-09-13

### Added

- OpenAI Responses and Gemini Generate Content function-tool wrappers for the six virtual memory commands, with provider-specific schemas, bounded argument validation, correlated errors and protocol-separated retry identities.
- A public neutral command executor and immutable generic capture mode. A fresh generic namespace can serve OpenAI, Gemini and Claude without falsely labeling another provider's notes as Claude output; existing Claude namespaces preserve their identities and reject opposite-mode reuse.
- A deterministic protocol example that shares a note across three interfaces, preserves original Responses/Gemini history and signature sentinels, collects correlated failures, and handles a final reply without calls. CI runs the example from the source checkout.

### Limits

- Wrappers handle individual completed calls. The host owns streaming assembly, candidate selection, complete conversation history, API requests and bounded model loops. Gemini Interactions and OpenAI Chat Completions are separate protocols.
- No live provider/model session was used. These are locally verified protocol adapters, not consumer-memory imports or proof of model performance. [Integration guide](docs/PROVIDER-TOOLS.md).

## [2.0.0-rc.3] — source release candidate, 2026-09-13

### Added

- A native Anthropic `memory_20250818` text adapter over scoped SQLite: six virtual file commands, strict paths, host policy, source revisions, dependent-memory invalidation, deletion and durable retry receipts. The `/adapters` export supports a manual Messages loop and a structural SDK runnable without a mandatory Anthropic dependency.
- An executable local native-command example and package/CI checks. No Claude API session or production integration is implied.
- A public cleaned LongMemEval S retrieval baseline covering 499/500 cases, with a verified source checksum, exact exclusion manifest, raw per-case results and independent score recomputation. Complete evidence coverage was 406/499 at 20 retrieved turns; answer quality remains unevaluated.

### Fixed

- Added explicit `question-day` timestamp compatibility for supplied evaluation histories while retaining strict-instant validation by default. Reports preserve source dates and disclose every effective cutoff and affected-session count.

### Limits

- Native files are text only, private, create-exclusive and untrusted by default. Empty directories are implicit; editing after an adapter restart requires a new view. Deletion requires explicit host permission.
- Evaluation uses day-level compatibility and excludes one oversized turn before scoring. Its retrieval metrics are not published answer scores or evidence of AGI. [Raw evaluation and limitations](docs/evaluation/LONGMEMEVAL-S-BASELINE.md).

## [2.0.0-rc.2] — source release candidate, 2026-09-13

### Added

- Exact supplied transcript capture for generic, Codex and Claude visible-message JSONL, bounded original-source pages, and explicit document/image extraction callbacks.
- A regular-file connector with explicit foreground watching, stable transcript retry identities, partial-final-row handling, and replay-blocking source tombstones.
- Durable observation and model jobs with leases, retries, bounded calls/bytes/time, source revalidation before commit, and source-backed model freshness checks.
- Typed skill candidates, controller-supplied trial evidence or verifier callbacks, outcome-gated promotion/retirement, and retrieval/use traces. Generated content remains fallible evidence.
- Incremental SQLite embedding indexes and hybrid recall through explicitly configured providers; model/revision/dimension checks, cancellation and response bounds.
- Validity/knowledge-time queries, scoped pagination, atomic controller operations, entity aliases and evidence-linked traversal, and isolated branch staging with atomic merges.
- An authenticated loopback HTTP service and live inspector, dependency-free Python client, additional CLI/MCP runtime interfaces, and explicit OpenAI-compatible provider adapters.
- A deterministic 13-check capture-to-skill-to-shared-lesson demonstration, transport/runtime regression tests, Python CI, and installed-package checks for the new exports.

### Fixed

- Runtime provenance and persisted envelope validation, duplicate/no-progress proposals, source changes during asynchronous work, and replay after source forgetting.
- Stale skill/model visibility after evidence correction or failed outcomes, untrusted branch result handling, cross-owner receipt shadowing, merge rollback, and forgotten-result replay.
- HTTP token/scope enforcement, revocation during delayed requests, response bounds, controller-state mutation restrictions, and inspector state across reconnects.
- Python redirect handling, malformed responses, timeout errors, and input/response byte limits.

### Limits

- Providers, job execution, trial verification and workspace publication are explicit controller responsibilities. There is no installed scheduler, automatic model download, cloud synchronization or model-weight training.
- The learning demonstration uses scripted fixtures and real local APIs. It does not establish general task improvement, AGI, or superiority over other memory systems.
- This changelog describes the source candidate, not a published npm/PyPI release or production deployment. See [runtime contracts](docs/RUNTIME.md) and [evaluation limits](docs/EVALUATION.md).

### Evaluation and measured implementation changes

- Added an offline LongMemEval v1 retrieval adapter and CLI with isolated baselines, evidence-session metrics, label-leakage guards, reproducible tie-breaking, raw-file fingerprints and bounded optional embeddings. Answer quality remains unevaluated.
- Repaired a SQLite planner regression using grouped term postings. The synthetic 100,000-record exact-ID p95 measured 0.332 ms and broad-query p95 411.906 ms; these are local workload observations, not guarantees.
- Reduced new posting-table storage with `WITHOUT ROWID` while preserving existing table layouts and durability defaults. Added measured write-cost and batching tradeoffs to the evaluation report.

## [2.0.0-rc.1] — source release candidate, 2026-09-12

### Added

- Embedded SQLite memory with source provenance, owner/workspace visibility, correction cascades, keyed conflicts, typed checkpoints, controller outcomes, and bounded context compilation.
- Portable owner snapshots with atomic restore, retry identity, consistent size limits, and explicit cross-agent provenance omissions.
- Real CLI and MCP stdio interfaces, bounded tool responses, and launch-time capability controls.
- Optional single-pass reflection with caller-selected providers, source/outcome revision checks, independent controller validation, and no automatic memory writes.
- Executable 14-check handoff/correction demo, synthetic retrieval probe, source-linked research, and a responsive static site candidate with inspectable recorded evidence.

### Fixed

- RRF score dilution (#21), keyword-only hydration, and awaited paginated BM25 startup with configurable coverage diagnostics (#22).
- Scoped erasure, graph hydration, cross-instance cache revalidation, immutable collection configuration, backend credentials/timeouts, and embedding dimension checks.
- Private high-priority broadcast content leaking onto the shared critical channel.
- Snapshot idempotency/size mismatches, conflicting handoff state, stale reflection proposals, and valid context being crowded out by failed evidence.
- Broken backend examples, unsupported documentation claims, outdated runtime requirements, dependency update backlog, and nonexistent Dependabot labels.

### Changed

- Node >=22.16 required; CI covers Node 22.16/24 and the installed package.
- Explicit IDs required for erasure. Unsafe historical URL-only destructive maintenance helpers fail closed; scoped nondestructive replacements are available.
- Prerelease publication uses the next tag and verifies release identity. No npm release or production website deployment is implied by this source changelog.

Read [migration](docs/MIGRATION-v2.md), [issue disposition](docs/ISSUE-AUDIT-2026-09-12.md), and [evaluation limits](docs/EVALUATION.md).

## Historical release notes

The entries below preserve earlier release descriptions. Their terminology is historical; current behavior and limitations are described in the maintained contracts above.

## [1.0.1] — 2026-02-24

### Security

- **Docker Compose hardened** — All service ports now bind to `127.0.0.1` instead of `0.0.0.0`, preventing accidental public exposure of Qdrant, Redis, FalkorDB, and MongoDB on cloud deployments
- **CI security audit enforced** — Replaced permissive `npm audit || true` with strict `npm audit --omit=dev --audit-level=high` in both CI and publish workflows; builds now fail on high/critical vulnerabilities
- **Dependency scripts disabled in CI** — Added `--ignore-scripts` to `npm ci` in CI workflow to prevent supply-chain attacks via malicious postinstall scripts
- **Dependabot enabled** — Automated weekly dependency updates for both npm packages and GitHub Actions, with separate labels for triage

## [1.0.0] — 2026-02-23

### Added

- **Vector memory store/recall/forget** — Store, retrieve, and delete memories using dense vector embeddings via Qdrant for semantic search
- **BM25 hybrid search** — Combine sparse BM25 keyword matching with dense vector search for combined lexical and semantic retrieval
- **Spreading activation** — Graph-based spreading activation traversal that surfaces related memories contextually, even when semantic similarity is low
- **Temporal sequences** — Automatically discover and replay ordered event sequences; predict likely next events from a current trigger
- **Pattern mining** — Mine co-occurrence clusters, entity correlations, recurring errors, and anomalies from the memory corpus
- **Dream consolidation** — Background consolidation job that deduplicates, merges near-duplicate memories, strengthens frequently accessed facts, and prunes stale entries
- **Cross-bot synthesis** — Fleet-wide knowledge synthesis discovers consensus, contradictions, blind spots, and complementary knowledge across all agent instances
- **Conversation digests** — Automatically compress and summarize long conversation histories into concise, searchable digests
- **Observational memory** — Passive background observation mode that captures environmental signals and inferences without explicit store calls
- **Theory of Mind for Agents (TOMA)** — Query what a specific bot knows about a topic from its own perspective; supports multi-agent knowledge attribution
- **Memory-R1 feedback** — Reinforcement-style feedback loop (positive/negative signals) that promotes or demotes memories based on retrieval usefulness
- **Cognitive intent detection** — Automatically classify the intent behind incoming text (storing facts, querying, reflecting, planning) to route memory operations intelligently
- **Proactive queries** — Agents can subscribe to memory topics and receive push notifications when relevant new memories arrive
- **Knowledge graph via FalkorDB** — Persist entity relationships and semantic links in a property graph; enables multi-hop reasoning over stored knowledge
- **Cross-agent broadcast via Redis** — Publish memory events to a Redis pub/sub channel so all agents in a fleet receive real-time memory updates
- **Configurable backends** — Swap vector store (Qdrant), graph store (FalkorDB), document store (MongoDB), and cache (Redis) independently via environment variables
- **Auto-collection creation** — Collections are created automatically on first use with sensible defaults; no manual setup required
- **Ollama/OpenAI embedding support** — Generate embeddings locally via Ollama or via the OpenAI-compatible API; configure with a single env variable
- **Smart compaction** — Intelligently compact memory collections by merging redundant entries while preserving semantic coverage
- **Memory decay** — Time-aware decay weighting that reduces the retrieval score of old, unaccessed memories to surface fresher context
- **Memory feedback** — Per-memory signal API allowing callers to mark recalled memories as useful or wrong for continuous quality improvement
- **Fleet synthesis** — Aggregate and reconcile knowledge across a distributed fleet of agents into a unified, deduplicated knowledge base
- **Memory lessons** — Auto-extract actionable lessons, anti-patterns, gotchas, and corrections from conversation history
- **Memory preferences** — Track and surface inferred user or agent preferences (tools, languages, styles, workflows) with confidence scores
- **Memory sequences** — Discover temporal sequences (after A, B typically follows within N hours) and expose them for planning and prediction
- **Memory patterns** — Surface topic clusters, co-occurrence patterns, and correlation matrices mined from the stored memory corpus
- **Memory timeline** — Retrieve memories filtered and sorted by time range for chronological context reconstruction
- **Memory blocks** — Named shared memory blocks (fleet-wide working memory) readable and writable by all agents in the fleet
- **Memory consolidation** — On-demand deep consolidation: finds contradictions, merges near-duplicates, promotes popular memories, and demotes stale ones
- **Memory dream** — Asynchronous background dream consolidation pass with a status/report endpoint to check progress
- **Anomaly detection** — Identify statistically unusual memory entries or patterns that deviate significantly from established knowledge
- **Correlation analysis** — Compute and store pairwise correlation between memory topics and entities to reveal hidden relationships

[1.0.1]: https://github.com/28naem-del/mnemosyne/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/28naem-del/mnemosyne/releases/tag/v1.0.0
