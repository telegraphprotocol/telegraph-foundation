## What this is

The **PyTorch weights of the fine-tuned MiniCheck foundation** `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` (release `minicheck-deberta-v3-large-512-with-ref-v1`), as a standard Hugging Face DeBERTa-v2 sequence-classification model.

**Only people who train adapters need these files.** Validators and runnable-executor operators do not.

The foundation release holds the model in the form validators run (ONNX and the engine), which cannot be trained further. An adapter is a delta on these exact weights, so train from these files, not from the original `lytang/MiniCheck-DeBERTa-v3-Large`. The adapter kit's trainer checks the hashes below and refuses anything else.

## Use

```bash
bash scripts/download-foundation.sh foundation --training-base
```

in the [adapter kit](https://github.com/telegraphprotocol/telegraph-wasm-baseline). The script downloads `model.safetensors` and `config.json` into `foundation/training-base/` and checks them. The tokenizer is the foundation release's `tokenizer.json`.

## Files

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `model.safetensors` | 1,740,304,440 | `49bca68b9a2988f5ded2fe43407460d1c0e97b42b902ead7d2b699841b84b891` |
| `config.json` | 1,031 | `5116f3a0490b00a695ef87f14eb7c33a38ae8970115e5fcdab226c29ebf0512d` |

## Provenance

A full fine-tune of `lytang/MiniCheck-DeBERTa-v3-Large` (MIT licence), trained to judge an answer against a reference answer. `model.safetensors` is 394 float32 tensors.
