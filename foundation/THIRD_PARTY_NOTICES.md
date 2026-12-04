# Third-party notices

## MiniCheck model

The released graph and external weights derive from **lytang/MiniCheck-DeBERTa-v3-Large**, revision `2f2d01a54fa022a7ffadb76260e1ea8bc88c82bb`.

Model and original model card: https://huggingface.co/lytang/MiniCheck-DeBERTa-v3-Large/tree/2f2d01a54fa022a7ffadb76260e1ea8bc88c82bb

The pinned model card declares the model license as **MIT**. Credit: Liyan Tang and the MiniCheck authors, “MiniCheck: Efficient Fact-Checking of LLMs on Grounding Documents” (EMNLP 2024). MiniCheck is fine-tuned from microsoft/deberta-v3-large. Retain the upstream model attribution when redistributing derived artifacts. The model card's declaration describes these model artifacts; the separate MiniCheck source repository carries its own license.

The tokenizer is the pinned model's tokenizer. Telegraph exports a frozen F32 graph with adapter inputs; participant-trained deltas are distributed separately. This release does not change the model's upstream license or claim ownership of the base weights.

## Foundation engine and participant runtime

The engine executes the graph in WebAssembly and includes Rust dependencies from the Tract ecosystem, licensed under their upstream MIT/Apache-2.0 terms. Tract: https://github.com/sonos/tract .

The participant host runtime uses Wasmtime v51.0.0 (Apache-2.0 WITH LLVM-exception). Its C API headers and license are retained in the kit at `pkg/wasm/runtime/internal/wt/include/`. Wasmtime: https://github.com/bytecodealliance/wasmtime .

Telegraph participant tooling and its license: https://github.com/telegraphprotocol/telegraph-wasm-baseline . Dependency source/license notices remain in their respective source packages.

## MIT license terms

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## This folder: fine-tuned weights

The weights in this folder (`foundation.onnx.data`, `head.safetensors`) are a **further fine-tune** of the model above, made by Telegraph (manifest revision `full-ft-ref-v4-seed1`). The frozen graph (`foundation.onnx`), the tokenizer and the engine are the same files as in the MiniCheck 512 release. The upstream attribution above applies to this folder as well; this folder does not change the base model's upstream license or claim ownership of it.
