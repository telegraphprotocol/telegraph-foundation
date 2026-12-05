## Training files (for adapter trainers only)

`model.safetensors` and `config.json` are the **PyTorch weights of this foundation**, as a standard Hugging Face DeBERTa-v2 sequence-classification model. **Validators and runnable-executor operators do not need them.**

The files above hold the model in the form validators run (ONNX and the engine), which cannot be trained further. An adapter is a delta on these exact weights, so train from these two files, not from the original `lytang/MiniCheck-DeBERTa-v3-Large`. The [adapter kit](https://github.com/telegraphprotocol/telegraph-wasm-baseline) fetches and checks them with `bash scripts/download-foundation.sh foundation --training-base`, and its trainer refuses any other weights. The tokenizer is the `tokenizer.json` above.

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `model.safetensors` | 1,740,304,440 | `49bca68b9a2988f5ded2fe43407460d1c0e97b42b902ead7d2b699841b84b891` |
| `config.json` | 1,031 | `5116f3a0490b00a695ef87f14eb7c33a38ae8970115e5fcdab226c29ebf0512d` |

A full fine-tune of `lytang/MiniCheck-DeBERTa-v3-Large` (MIT licence), trained to judge an answer against a reference answer. `model.safetensors` is 394 float32 tensors.
