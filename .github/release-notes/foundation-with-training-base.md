## What this is

A **fine-tuned** variant of `lytang/MiniCheck-DeBERTa-v3-Large` for the Telegraph node. It judges an answer against a reference answer and ships with `head.safetensors`, the model's own two-class classifier, so the node can score with the foundation alone (the fallback for intents with no adapter, and the opponent a new adapter must beat).

This release holds **two sets of files for the same model**:

- **The foundation** (ONNX graph, weights, head, tokenizer, engine): what validators and runnable executors run.
- **The training base** (`model.safetensors`, `config.json`): the same weights as a PyTorch model, which **only adapter trainers need**.

**Foundation identity** (SHA-256 of `foundation.json`):

`ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726`

This is the node's `FOUNDATION_MODEL_HASH`. Manifest revision: `full-ft-ref-v4-seed1`.

## Not compatible with the earlier release

This is a **different identity** from `minicheck-deberta-v3-large-512-v1` (`675c4647469e021e184631ad5bf2b68ca518fcdc192100eee439a420a757300c`). The graph (`foundation.onnx`), tokenizer and engine are the same files; the weights are new and `head.safetensors` is added.

- Adapters built against the earlier release do **not** fit this foundation. Rebuild them against this `foundation.json`.
- Use adapter kit tools built from the current Telegraph code. An older build rejects the manifest's `head` key.
- A node on an older binary refuses this manifest.
- The first node start on a new foundation marks every adapter built for the old one as Superseded.

## Files

Foundation (validators, executors):

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `foundation.json` | 732 | `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` |
| `foundation.onnx` | 2,017,625 | `d59b85650bd3a31f4b29e6c23693336bd5a30674dc6431ea86905b9274b4f46f` |
| `foundation.onnx.data` | 1,740,247,040 | `fe6cc0ab8bd5edf2c83537f8578131bddb83376af55c04e84c50ca82c6ad761f` |
| `head.safetensors` | 8,392 | `23ce7d5588acea643b4bb7f2f2aae0dd5821b1f219ceb4807793d931728c9aff` |
| `tokenizer.json` | 8,648,917 | `8bfb874b90f3b3ea9481289bf351eef77462f0935f526ea107f53789708cc5d4` |
| `foundation_engine.wasm` | 16,213,591 | `7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8` |
| `SHA256SUMS`, `THIRD_PARTY_NOTICES.md` | | integrity list and attribution |

Training base (adapter trainers only):

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `model.safetensors` | 1,740,304,440 | `49bca68b9a2988f5ded2fe43407460d1c0e97b42b902ead7d2b699841b84b891` |
| `config.json` | 1,031 | `5116f3a0490b00a695ef87f14eb7c33a38ae8970115e5fcdab226c29ebf0512d` |
| `SHA256SUMS.training-base` | | integrity list for these two files |

Tokenizer and engine are unchanged from the earlier release. The same files are in [`foundation/`](https://github.com/telegraphprotocol/telegraph-foundation/tree/main/foundation) and [`training-base/`](https://github.com/telegraphprotocol/telegraph-foundation/tree/main/training-base) on `main` (the weights through Git LFS).

## Download and verify

Download the foundation files into one directory, then:

```bash
sha256sum -c SHA256SUMS      # macOS: shasum -a 256 -c SHA256SUMS
```

Every line must print `OK`. Keep `foundation.onnx` and `foundation.onnx.data` next to each other. If you also downloaded the training base, check it the same way with `SHA256SUMS.training-base`.

## Input format

Up to **512 tokens**:

```
### Task:
<question, cut to 400 characters>

### Reference:
<reference answer, cut to 700 characters>

### Answer:
<the answer being judged>
```

With no reference the node falls back to the older two-part template, which this model was not trained on.

## Run it in a Telegraph node

Put the foundation files in one folder, the same path on every validator:

| Setting | Value |
|---|---|
| `FOUNDATION_MODEL_PATH` | path to `foundation.json` |
| `FOUNDATION_MODEL_HASH` | `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` |
| `FOUNDATION_MODEL_VERSION` | `minicheck-deberta-v3-large` |
| `FOUNDATION_ENGINE_WASM_PATH` / `_HASH` | path to `foundation_engine.wasm` / `7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8` |
| `FOUNDATION_LANES` | `4` (more can crash the engine) |
| `TOKENIZER_JSON`, `TOKENIZER_SHA256` | leave unset: the node follows the manifest |

The node refuses to start if the manifest hash differs from `FOUNDATION_MODEL_HASH`. Full steps: [`foundation/README.md`](https://github.com/telegraphprotocol/telegraph-foundation/blob/main/foundation/README.md). Validators do not need the training base.

## Train an adapter

An adapter is a delta on these exact weights, so train from `model.safetensors` and `config.json`, not from the original `lytang/MiniCheck-DeBERTa-v3-Large`. The [adapter kit](https://github.com/telegraphprotocol/telegraph-wasm-baseline) fetches and checks the training base with `bash scripts/download-foundation.sh foundation --training-base`, and its trainer refuses any other weights. The tokenizer is the `tokenizer.json` above. `model.safetensors` is 394 float32 tensors.

## Notes

- The manifest's `model` field keeps the base model's name because the adapter kit tools refuse any other name. The real identity is the manifest hash above, and `revision` marks these as fine-tuned weights.
- `head.safetensors` belongs to this export. Do not mix it with other weights.
- These hashes establish compatibility, not model quality.

## License and attribution

Derived from `lytang/MiniCheck-DeBERTa-v3-Large` (MIT per its model card), itself fine-tuned from `microsoft/deberta-v3-large`. Upstream attribution is kept in `THIRD_PARTY_NOTICES.md`, which also notes that these weights are a further fine-tune.
