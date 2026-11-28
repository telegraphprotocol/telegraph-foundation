# Telegraph Foundation Model

Telegraph's current scoring foundation is **MiniCheck-DeBERTa-v3-Large**, with `lora-v2` safetensors adapters executed on a shared WASM foundation. Updated 28 November 2026 from read-only Beta3 and optimized-artifact inspections.

- [Current model inventory](MODEL-INVENTORY.md): deployed foundation, tokenizer, engine, GENERIC adapter and separate model roles.
- [Optimized foundation handoff](OPTIMIZED-HANDOFF.md): Memory64 candidate, context variants, all sixteen 512-token adapter SHA-256 hashes and benchmark evidence.
- [Historical ModernBERT release](historical-modernbert.md): archived identity and instructions, incompatible with the current model.

## Deployed and candidate foundations

| Stack | Context | Foundation manifest SHA-256 |
|---|---|---|
| Beta3 deployed | 512 | `675c4647469e021e184631ad5bf2b68ca518fcdc192100eee439a420a757300c` |
| Optimized candidate | 512 | `17d1308a452dc5108cf51ac03f8c07c02edb5e1794269bf82c71b0547d77c1c5` |
| Optimized candidate | 2048 | `464ea7502d890795aed7bcfb7c934b6f13a62a7aa05b2df481c13ac78e1954b3` |
| Optimized candidate | 5120 | `759afa69e060acc420c65f2ce96e9fc94573cb1d52253acaefdea8068774e2af` |

A foundation identity is SHA-256 of the **manifest bytes**, not the graph alone. The `tg-foundation-v3` manifest pins the separate ONNX graph, external weights, tokenizer and base revision. Adapters must match that exact manifest and tokenizer. Registration's historical `wasm_hash` field uses Ethereum **Keccak-256 of the safetensors artifact**.

## Publication status

At inspection, the only GitHub Release was `modernbert-base-lora16-v1`. It is historical; its downloadable files are not the current MiniCheck stack. This update publishes documentation and inventories only. It does not upload MiniCheck binary assets, create a new release, or deploy to Beta3. Obtain the approved matching artifact set from the operators until a MiniCheck release is published; do not substitute the old release or recreate files and assume identical hashes.

## Compatibility

The base is `lytang/MiniCheck-DeBERTa-v3-Large` at revision `2f2d01a54fa022a7ffadb76260e1ea8bc88c82bb`, with 24 layers, hidden size 1024, two-class head and score `logit[1] - logit[0]`. Plain LoRA rank 1–16 supports `attn.query`, `attn.key`, `attn.value`, and `attn.out`. Package metadata uses `format_version="2"` and `abi="lora-v2"`; tensors are F32.

One shared weight set serves scoring lanes. `FOUNDATION_POOL_SIZE` and `FOUNDATION_INTERRUPT` are retired. Use `FOUNDATION_LANES` and the memory setting supported by the exact binary/engine pair. Memory64 needs its compatible node and engine; changing a memory flag alone is insufficient.

For export and qualification, see [Train an Evaluator Adapter](https://docs.telegraphprotocol.com/docs/scoring/train-a-scoring-adapter). The current exporter is `tools/minicheck/export_adapter.py` in the node source. Confirm a public runner/exporter supports MiniCheck before relying on the historical adapter kit.

## Licensing

This documentation update does not republish model weights. The old release's ModernBERT Apache-2.0 statement applies to those historical assets; consult the MiniCheck model's upstream license and terms before redistributing its artifacts.
