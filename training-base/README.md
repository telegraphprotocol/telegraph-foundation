# Training base for the MiniCheck foundation

The PyTorch form of the fine-tuned foundation in [`../foundation`](../foundation) (identity `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726`, release `minicheck-deberta-v3-large-512-with-ref-v1`).

`foundation/` holds the model in the form validators run (ONNX and the engine). It cannot be trained further. This folder holds the same weights as a standard Hugging Face DeBERTa-v2 sequence-classification model, which adapter training reads. An adapter is a delta on these exact weights, so train from this folder, not from the original `lytang/MiniCheck-DeBERTa-v3-Large`.

Only people who train adapters need it. Validators and runnable-executor operators do not.

| File | Size | SHA-256 |
|---|---|---|
| `model.safetensors` | 1,740,304,440 bytes | `49bca68b9a2988f5ded2fe43407460d1c0e97b42b902ead7d2b699841b84b891` |
| `config.json` | 1,031 bytes | `5116f3a0490b00a695ef87f14eb7c33a38ae8970115e5fcdab226c29ebf0512d` |

`model.safetensors` is stored with Git LFS. The adapter kit checks both hashes before it trains.

The weights are a full fine-tune of `lytang/MiniCheck-DeBERTa-v3-Large` (MIT licence), trained to judge an answer against a reference answer. The tokenizer is `../foundation/tokenizer.json`.
