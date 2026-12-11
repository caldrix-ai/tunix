# What was verified

This page says what each tunix command was checked against, on which models and on which machines, and what was not checked. A check named here ran; nothing else is claimed. No speed figure is given for any command.

"At our desk" means one Linux x86_64 machine. "On one Mac" means one Apple M1 Max, where each check named ran once.

## tunix quantize

The reference is llama.cpp's converter and quantizer, at one pinned version.

- At our desk, SmolLM2-135M-Instruct, Qwen2.5-0.5B-Instruct, Qwen3-0.6B, Qwen3.5-0.8B and TinyLlama-1.1B-Chat-v1.0 each gave the reference's file under thirteen recipes: `Q8_0`, `Q6_K`, `Q5_K_M`, `Q5_K_S`, `Q5_1`, `Q5_0`, `Q4_K_M`, `Q4_K_S`, `Q4_0`, `IQ4_NL`, `Q3_K_L`, `Q3_K_M` and `Q3_K_S`. The files are equal byte for byte, with one exception: in Qwen3.5-0.8B's files, 3 of 288 values of one small tensor differ from the reference's by one bit.
- The other eighteen recipes, and every recipe with an importance matrix, equal the reference's files on small test models. That is the only check claimed for them.
- With `--stream`, SmolLM2-135M-Instruct, Qwen2.5-0.5B-Instruct, Qwen3-0.6B and TinyLlama-1.1B-Chat-v1.0 streamed from Hugging Face gave the reference's file byte for byte under `Q8_0` and `Q4_K_M`, and Qwen3.5-0.8B gave the file tunix writes without `--stream`.
- Two LoRA adapter repos, two bitsandbytes nf4 repos and a QLoRA adapter over one of them gave, under `F32` and the thirteen recipes, the reference's file of the same folded or dequantized weights. The fold and the dequantization themselves are not part of that check.
- The `Q4_K_M` files of SmolLM2-135M-Instruct, Qwen2.5-0.5B-Instruct, Qwen3-0.6B and Qwen3.5-0.8B each ran once to completion under `caldrix run`. Their tokens were not compared with anything. At our desk, no file of another recipe written by tunix was run.
- On one Mac, `tunix quantize --stream` wrote a whole 35B Qwen3.5 model with experts to `Q8_0`, the same file byte for byte as at our desk, where it equals the reference's but for 6 of 960 values of that small tensor, one bit apart. Caldrix loaded that file there and gave 16 tokens, with no reference to say they are right.

## tunix lora

The reference is PEFT's LoRA on PyTorch, computed in double precision.

- At our desk, on SmolLM2-135M-Instruct, Qwen2.5-0.5B-Instruct, Qwen3-0.6B and the nf4 checkpoint `unsloth/Qwen3-0.6B-bnb-4bit`, the first training step's loss and every adapter gradient stood within a bound of the reference's. The bound is a fixed multiple of PyTorch's own single-precision error on the same step. This held with the compiled step and with the portable step.
- On each of those bases, PEFT loaded the written adapter strictly, and `caldrix run` on it gave the 16 tokens PyTorch gives with PEFT holding the same adapter.
- On one Mac, the first step on the GPU of a `tunix lora` on Qwen2.5-0.5B-Instruct stood within the same bound of the reference's. The GPU step's default form holds part of its arithmetic to a bound and not to exact bytes; it was checked on that one model.
- Only the first step is compared with the reference on a real model. Steps after the first are compared on a small test model alone.
- Where tunix's training steps were timed beside PEFT's on the same model and batches, once at our desk and once on the one Mac, tunix took longer.

## tunix grpo

The reference is TRL's GRPO trainer.

- At our desk, on Qwen2.5-0.5B-Instruct, in one run: the first step's prompts, decoded completions, rewards and advantages equal the reference's, and its loss and every adapter gradient stood within the bound `tunix lora` is held to. PEFT loaded the written adapter strictly.
- `caldrix run` on that adapter gave PyTorch's 16 tokens, which on that prompt are also the base model's own, so that check does not tell a trained adapter from none.
- On one Mac, the first step on the GPU on the same model stood within the same bound of the reference's.
- Not checked on a real model: another base, a `--beta` above zero, `--from`, and any step after the first.

## Datasets

The reference is Arrow's Parquet reader.

- At our desk, `--data hf:<owner>/<name>` was checked on sixteen public datasets, each at one commit and one split: the first 200 rows tunix read equal the rows the reference reads, mapped to examples by a second implementation of the layouts [tunix lora](lora.md#the-examples) describes. The datasets: `mlabonne/guanaco-llama2-1k`, `mlabonne/FineTome-100k`, `HuggingFaceH4/ultrachat_200k`, `HuggingFaceH4/no_robots`, `HuggingFaceTB/smoltalk`, `yahma/alpaca-cleaned`, `databricks/databricks-dolly-15k`, `OpenAssistant/oasst1`, `Open-Orca/SlimOrca`, `teknium/OpenHermes-2.5`, `allenai/ai2_arc`, `Rowan/hellaswag`, `truthfulqa/truthful_qa`, `rajpurkar/squad`, `stanfordnlp/imdb` and `roneneldan/TinyStories`. Four of them (`allenai/ai2_arc`, `Rowan/hellaswag`, `truthfulqa/truthful_qa` and `rajpurkar/squad`) were read with `--columns`.
- Those sixteen datasets' files are all compressed with Snappy and use the plain, dictionary and run-length encodings. Zstandard and gzip compression, the delta encodings, the second page version and columns of numbers with a fraction were checked on test files the reference's writer wrote, each read equal to the reference's reading of it; none was checked on a real dataset.
- Not checked on a real dataset: rows after the first 200, a split of several files read past its first, a gated or private dataset, and a split converted only in part. The last three are checked on small test datasets served from the same machine; rows after the first 200 of a real dataset were not checked at all. No model was trained on a real dataset from Hugging Face.

## The release archives

- A Linux archive built at our desk ran there, unpacked on its own with nothing else on `PATH`: `tunix --version`, a `Q4_K_M` quantize and a two-step `tunix lora` of SmolLM2-135M-Instruct, which took the compiled step and linked with the `ld.lld` in the archive.
- On one Mac, a macOS archive built ahead of the first release was installed with the install script and ran with nothing else on `PATH`: `tunix --version`, a `Q4_K_M` quantize of SmolLM2-135M-Instruct that wrote the same file, byte for byte, as the Linux archive built with it, and a short `tunix lora` and a short `tunix grpo` on Qwen2.5-0.5B-Instruct, each of which trained on the GPU and wrote its adapter.
- That Mac has Apple's developer tools installed; a Mac without them was not checked. No gradient was compared with a reference in the archive's runs: the other Mac checks above ran on builds made on that Mac.
