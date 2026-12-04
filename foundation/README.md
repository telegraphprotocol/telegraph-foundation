# Telegraph foundation: fine-tuned MiniCheck (with head)

The foundation the Telegraph node scores with after the "judge shown the reference" release: **MiniCheck-DeBERTa-v3-Large, fully fine-tuned** to judge an answer against a reference, exported for the node with a `head.safetensors` file.

This is a **different model identity** from the [MiniCheck 512 release](../MODEL-INVENTORY.md). The graph (`foundation.onnx`), the tokenizer and the engine are the same files; the weights are not. Adapters built against the release do **not** fit this foundation: rebuild them against this folder's `foundation.json`, with kit tools built from the current Telegraph code (an older build rejects the manifest's `head` key).

## Files

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `foundation.json` | 732 | `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` |
| `foundation.onnx` | 2,017,625 | `d59b85650bd3a31f4b29e6c23693336bd5a30674dc6431ea86905b9274b4f46f` |
| `foundation.onnx.data` | 1,740,247,040 | `fe6cc0ab8bd5edf2c83537f8578131bddb83376af55c04e84c50ca82c6ad761f` |
| `head.safetensors` | 8,392 | `23ce7d5588acea643b4bb7f2f2aae0dd5821b1f219ceb4807793d931728c9aff` |
| `tokenizer.json` | 8,648,917 | `8bfb874b90f3b3ea9481289bf351eef77462f0935f526ea107f53789708cc5d4` |
| `foundation_engine.wasm` | 16,213,591 | `7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8` |
| `SHA256SUMS`, `THIRD_PARTY_NOTICES.md` | | integrity list and attribution |

The foundation identity is the SHA-256 of `foundation.json`: **`ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726`**. It is the node's `FOUNDATION_MODEL_HASH`.

`foundation.onnx.data` (1.74 GB) is stored with **Git LFS**. Clone with `git lfs` installed, or run `git lfs pull` afterwards.

Verify (every file must print `OK`):

```bash
cd foundation
sha256sum -c SHA256SUMS      # macOS: shasum -a 256 -c SHA256SUMS
```

## What is in the manifest

`foundation.json` (`format: tg-foundation-v3`): base `lytang/MiniCheck-DeBERTa-v3-Large`, `revision: full-ft-ref-v4-seed1`, layout `lora-v2/deberta-v2`, f32, `max_tokens: 512`, vocabulary 128100, plus `head` / `head_sha256` for `head.safetensors`.

- The `model` field keeps the base model's name because the adapter kit tools refuse any other name. The real identity is the manifest hash above, and the `revision` says these are fine-tuned weights.
- `head.safetensors` is the exported model's own two-class classifier. The node uses it to build a zero-change adapter package in memory, so it can score with **the foundation alone** (the generic fallback for intents with no adapter, and the opponent a new adapter must beat). It is part of the same export: do not mix a head with other weights.

## Input the model expects

The judge is trained on the reference template, up to 512 tokens:

```
### Task:
<question, cut to 400 characters>

### Reference:
<reference answer, cut to 700 characters>

### Answer:
<the answer being judged>
```

With a blank reference the node falls back to the older two-part template (`### Task` and `### Answer` only), which this model was not trained on.

## Run it in a Telegraph node

Put the six files in one folder, the same path on every validator, then:

| Setting | Value |
|---|---|
| `FOUNDATION_MODEL_PATH` | path to `foundation.json` |
| `FOUNDATION_MODEL_HASH` | `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` |
| `FOUNDATION_MODEL_VERSION` | `minicheck-deberta-v3-large` |
| `FOUNDATION_ENGINE_WASM_PATH` / `_HASH` | path to `foundation_engine.wasm` / `7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8` |
| `FOUNDATION_LANES` | `4` (one foundation environment holds about 4 lanes; more can crash the engine) |
| `TOKENIZER_JSON`, `TOKENIZER_SHA256` | leave unset: the node follows the manifest |

The node refuses to start if the manifest hash differs from `FOUNDATION_MODEL_HASH`. A node on an older binary refuses this manifest (unknown field `head`). The first start on a new foundation marks every adapter built for the old one Superseded; with a head file the foundation then ranks intents that have no adapter. The full rollout steps are in the Telegraph repository, `deploy/haider-add-reference-into-ranking.deploy`.

## How it was made

A full fine-tune of the pinned MiniCheck model, merged onto the base weights and exported with `tools/minicheck/export_foundation.py` from the Telegraph repository (graph and tokenizer unchanged, weights and head new). The ONNX graph was checked against the PyTorch model (difference under 1e-5), and the real engine against PyTorch (worst difference 6.6e-5 on held-out rows), when it was exported. These checks show the export is faithful, not how good the model is.
