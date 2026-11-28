# Telegraph Foundation Model

Use the **512-token MiniCheck foundation** to build and run Telegraph evaluator adapters. The participant artifact is a `lora-v2` safetensors delta; the released foundation and engine supply the base model and execution runtime.

## Current release

[MiniCheck DeBERTa v3 Large — 512-token foundation](https://github.com/telegraphprotocol/telegraph-foundation/releases/tag/minicheck-deberta-v3-large-512-v1)

Download all files into one directory:

```bash
mkdir -p foundation
cd foundation
BASE=https://github.com/telegraphprotocol/telegraph-foundation/releases/download/minicheck-deberta-v3-large-512-v1
for f in foundation.json foundation.onnx foundation.onnx.data foundation_engine.wasm tokenizer.json SHA256SUMS THIRD_PARTY_NOTICES.md; do
  curl -fL --retry 3 -O "$BASE/$f"
done
sha256sum -c SHA256SUMS
# macOS: shasum -a 256 -c SHA256SUMS
```

The [adapter kit](https://github.com/telegraphprotocol/telegraph-wasm-baseline) provides the training script, MiniCheck delta exporter, package validator, runnable executor and an equivalent download script. Follow its README for the complete workflow.

## Build an adapter

1. Train the pinned MiniCheck model with attention LoRA and a saved two-class classifier.
2. Export the checkpoint against this release's `foundation.json`.
3. Validate and repeat-score the exported safetensors package with the released engine.
4. Host the immutable package and a compatible HTTPS runnable endpoint.
5. Register using the package's Keccak-256 and pass network qualification.

Only inputs up to **512 tokens** are supported. Use the exact released artifacts throughout; changing a manifest or relabelling an old checkpoint does not make it compatible.

[Model inventory and required identities](MODEL-INVENTORY.md) · [Train an Evaluator Adapter](https://docs.telegraphprotocol.com/docs/scoring/train-a-scoring-adapter)

## License and attribution

The release includes `THIRD_PARTY_NOTICES.md` with the pinned MiniCheck model attribution and upstream license references. The former ModernBERT release is retained in release history and is not compatible with current adapters.
