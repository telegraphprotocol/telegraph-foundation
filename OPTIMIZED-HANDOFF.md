# Optimized MiniCheck foundation handoff

Updated 28 November 2026. The supplied handoff describes branch `fix/minicheck-two-k-runtime` at `d11480c0111a3802c7e7536cc5528c4505b5ff3e`. Remote inspection confirmed the three manifest hashes, the Memory64 engine hash, and all sixteen 512-token adapter hashes and headers on `100.24.199.194`.

This is the optimized candidate stack. The [Beta3 deployment snapshot](MODEL-INVENTORY.md) records the different foundation currently deployed on the main node. Do not overwrite that snapshot with candidate hashes before a verified cutover.

## Foundation identities

All variants use `lytang/MiniCheck-DeBERTa-v3-Large` revision `2f2d01a54fa022a7ffadb76260e1ea8bc88c82bb`, manifest format `tg-foundation-v3`, layout `lora-v2/deberta-v2`, F32 precision and vocabulary 128100.

Root: `/home/ubuntu/fullwasm-impl/checks/mem-diag-2k/` on `100.24.199.194`.

| Context | Manifest directory | Manifest SHA-256 |
|---|---|---|
| 512 | `fnd_512` | `17d1308a452dc5108cf51ac03f8c07c02edb5e1794269bf82c71b0547d77c1c5` |
| 2048 | `fnd_2048` | `464ea7502d890795aed7bcfb7c934b6f13a62a7aa05b2df481c13ac78e1954b3` |
| 5120 | `fnd_5120` | `759afa69e060acc420c65f2ce96e9fc94573cb1d52253acaefdea8068774e2af` |

The optimized graph SHA-256 is `a353d0ea135e8168233a1c4faef5780e7b7510fdb774d6360bf4db9ad972b924`. External weights are 1,740,247,040 bytes, SHA-256 `baeff68c6597be859e5b6a679ce06459277680c86b7487288ddbab1f925c0902`. Tokenizer SHA-256 is `8bfb874b90f3b3ea9481289bf351eef77462f0935f526ea107f53789708cc5d4`. The manifests pin the same graph, weights and tokenizer; they differ in context limit and therefore foundation identity. Manifest pins were inspected; the large external weight file was not rehashed in this documentation pass.

## Memory64 runtime

The handoff recommends `/home/ubuntu/replica/bin/telegraph-mem64` with engine `/home/ubuntu/fullwasm-impl/checks/mem64-impl/engine64/target/wasm64-unknown-unknown/release/tg_foundation_engine.wasm`, SHA-256 `f88b3998ef606e7370dd1106e7a0b3e6a4798f4a43621cab311c551efa137969` (rehash verified). The supplied evidence reports 0 ULP F32 parity in 12/12 runs and 3.87× four-lane speedup; those measurements were not rerun here. The binary and engine must be deployed as a compatible pair; setting a memory value alone does not convert wasm32 to Memory64.

## 512-token adapter inventory

Directory: `ad_512_all`. Every inspected package declares `lora-v2`, rank 8, alpha 16, targets `attn.query` and `attn.value`, maximum 512 tokens, and optimized foundation hash `17d1308a…`. There are five domain judgment packages plus judgment GENERIC and ten hybrid packages. File sizes range from 3,162,920 to 3,162,936 bytes.

The hashes below are **SHA-256 integrity hashes**, not the Keccak-256 values used by on-chain registration.

| Adapter File | SHA256 |
|---|---|
| `CODE_REVIEW.safetensors` | `5fe357a3b1ac31d3cf9327265992b2cdb64c737f67bb1aba62e93fabc96de415` |
| `CONTRACT_OBLIGATION_AUDIT.safetensors` | `4750e9d7bfb3bdca3da514372c09e29a929f5871427a2d1593caa763dacfeac0` |
| `CUSTOMER_TICKET_RESOLUTION.safetensors` | `70e2e30bd60c81877c7fc685fa481aa437779efe46d094f1ae093f150da281bd` |
| `EMAIL_SECURITY.safetensors` | `3ced783843343870691b4004eaba8cf602db19ba6b33f18688ca5666b5652eae` |
| `EVENT_OUTCOME_RESOLUTION.safetensors` | `7a80fcc0b0ca98ae1ada0216ee9efb0f5c0ce08aa72151e9ebe0787fa599d4a8` |
| `GENERIC.safetensors` | `c56135353b7f5cad908645bcfc36ba0a2b7451581b0ad1966816d8767023461b` |
| `LLM_OUTPUT_EVALUATION.safetensors` | `25048873f3bcdbab92588d5fa5bb9ee768c7e041d5e45348ed366feb69514449` |
| `OPTIMAL_EXECUTION_ROUTE.safetensors` | `e9300bf61d4fd405b2bd3002080dfcc5c6d6f6cff9569a4e113e7501bc2a74ae` |
| `PRODUCT_AUTHENTICITY.safetensors` | `e7bfad5b5faa2ab3ba66d3247e0d3ca5d15c804fdd0b53d0ffdfa588ebef43b9` |
| `SANCTIONS_SCREENING_MATCH.safetensors` | `fd4b1df92b1878b6373020b60a56a7c12aba6428fe4cda0ac1bddd2d77dcf250` |
| `SENTIMENT_ANALYSIS.safetensors` | `aae33f924f7af1a3f69534a60f965fd8a3d2b38bc63301a4ecedfb36d14f4f42` |
| `TASK_EXECUTION_QUALITY.safetensors` | `22ac4a0ff2bd5eb99ce27410d6431a0322303577347a60ef653f6f2e02ade7c3` |
| `THREAT_INTELLIGENCE.safetensors` | `2db211b0117679b43de348fd19a9b432b72e7daed62c702f1a43bcd0554b9e96` |
| `VENDOR_VERIFY.safetensors` | `8bb707ad014e5e4c794c851adaa644ed8ed9a58682169e33cc3cde78ab73654f` |
| `VULNERABILITY_TRIAGE.safetensors` | `44febc1c0f73aba4304a47a2550171410f0befcd53599eb6707b947711114e9e` |
| `WASH_TRADING_DETECTION.safetensors` | `6f8dcdff3213314fdac334ab60287d92444b8a82d73ce18b192c95a222830281` |

Matching context-specific sets are `ad_2048_all` and `ad_5120_all`. Their individual hashes were not checked in this pass. Do not mix these packages with the older Beta3 `675c4647…` manifest, even though the base model and tokenizer are the same.

## Candidate configuration

Use on a compatible Memory64 node after placing the verified artifacts. These are handoff settings, not Beta3's current settings or generic defaults:

```dotenv
FOUNDATION_MODEL_PATH=/path/to/fnd_512/foundation.json
FOUNDATION_MODEL_HASH=17d1308a452dc5108cf51ac03f8c07c02edb5e1794269bf82c71b0547d77c1c5
FOUNDATION_MODEL_VERSION=minicheck-deberta-v3-large
FOUNDATION_ENGINE_WASM_PATH=/path/to/tg_foundation_engine.wasm
FOUNDATION_ENGINE_WASM_HASH=f88b3998ef606e7370dd1106e7a0b3e6a4798f4a43621cab311c551efa137969
TOKENIZER_JSON=/path/to/fnd_512/tokenizer.json
JUDGMENT_WASM_DIR=/path/to/ad_512_all
HYBRID_WASM_DIR=/path/to/ad_512_all
FOUNDATION_LANES=4
FOUNDATION_MEMORY_MIB=16384
```

The handoff calls for migration `0049_escrow_bond_holds.sql` on the target database. Verify the target binary's migration requirements and available RAM before cutover. Changing the foundation hash triggers adapter compatibility revalidation; preserve rollback artifacts and use matching deltas.

## Benchmark evidence and longer contexts

The supplied handoff reports these results on the same 1,283-case suite; they were not regraded here:

| Run | correct_complete | strict_correct | +partial | p50 / p95 / mean |
|---|---|---|---|---|
| `MC512-opt-v2` | 680/1283 (53.00%) | 710/1283 (55.34%) | 842/1283 (65.63%) | 5.27 / 17.40 / 7.22 s |
| `MC2K-opt-v2` | 689/1283 (53.70%) | 718/1283 (55.96%) | 831/1283 (64.77%) | 6.06 / 22.20 / 8.98 s |

Evidence directories: `/home/ubuntu/stage15/runs/MC512-opt-v2/` and `/home/ubuntu/stage15/runs/MC2K-opt-v2/`.

The earlier full-model wasm32 2k memory failure is historical: the supplied optimized/Memory64 handoff supersedes the claim that it is the current unresolved blocker. It does not establish that Beta3 has been upgraded.

`MC5K-opt-v2` is a retry, with an earlier stalled attempt archived separately. The inspected driver log contains a start at `2026-11-28T00:48:07Z` and a ready message; this does **not** prove completion or a passing grade. The handoff specifies `EPOCH_STALL_SECONDS=7200`, `EPOCH_RUN_DEADLINE_SECONDS=43200`, `ADAPTER_SCORE_TIMEOUT=3600s`, `FOUNDATION_MEMORY_MIB=16384`, `FOUNDATION_LANES=1`, followed by a 200 smoke gate, the suite, grading (`G2_SAMPLE=0.4`) and replica restoration. These are experiment overrides, not production timeout recommendations.
