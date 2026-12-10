# tunix

tunix is a command-line tool that makes models for [Caldrix](https://github.com/caldrix-ai/caldrix) on your own machine. It quantizes a model into a GGUF file, trains a LoRA adapter from examples, and trains one from rewards. Nothing is sent anywhere: it downloads the model from Hugging Face, and a dataset when you name one there, and does the work locally.

## Install

```sh
curl -fsSL https://caldrix.ai/install-tunix.sh | sh
```

tunix ships for Linux x86_64 with glibc 2.38 or newer and for macOS 14.0 or newer on Apple silicon. See [install](docs/install.md).

## Start

Quantize a model from Hugging Face into one file:

```sh
tunix quantize HuggingFaceTB/SmolLM2-135M-Instruct --to Q4_K_M
```

Train a LoRA adapter from a file of examples, one JSON object per line:

```sh
tunix lora HuggingFaceTB/SmolLM2-135M-Instruct --data examples.jsonl -o my-adapter
```

Train an adapter from rewards, with prompts whose answers can be checked:

```sh
tunix grpo Qwen/Qwen2.5-0.5B-Instruct --data prompts.jsonl --reward number -o my-adapter
```

Run what you made with Caldrix:

```sh
caldrix run my-adapter
```

`tunix --help` prints every option, and `tunix notices` the licenses of what the binary includes.

## The three commands

- [`tunix quantize`](docs/quantize.md) turns a Llama, Qwen2, Qwen3 or Qwen3.5 model into one GGUF file at the recipe you name, written to be the file llama.cpp's own converter and quantizer write.
- [`tunix lora`](docs/lora.md) trains a LoRA adapter on your examples (a JSONL file, a Parquet file, or a dataset on Hugging Face with `--data hf:<owner>/<name>`) and writes it in the two files PEFT writes.
- [`tunix grpo`](docs/grpo.md) trains a LoRA adapter from rewards: it samples completions, scores them against each prompt's answer, and trains on the scores.

## What was verified

Each command was checked against a reference, and [verified](docs/verified.md) lists every check with what was not checked. No speed figure is given. In short:

- At our desk, SmolLM2-135M-Instruct, Qwen2.5-0.5B-Instruct, Qwen3-0.6B, Qwen3.5-0.8B and TinyLlama-1.1B-Chat-v1.0 each gave the reference's file under thirteen recipes: `Q8_0`, `Q6_K`, `Q5_K_M`, `Q5_K_S`, `Q5_1`, `Q5_0`, `Q4_K_M`, `Q4_K_S`, `Q4_0`, `IQ4_NL`, `Q3_K_L`, `Q3_K_M` and `Q3_K_S`. The files are equal byte for byte, with one exception: in Qwen3.5-0.8B's files, 3 of 288 values of one small tensor differ from the reference's by one bit.
- The other eighteen recipes, and every recipe with an importance matrix, equal the reference's files on small test models. That is the only check claimed for them.
- At our desk, on SmolLM2-135M-Instruct, Qwen2.5-0.5B-Instruct, Qwen3-0.6B and the nf4 checkpoint `unsloth/Qwen3-0.6B-bnb-4bit`, the first training step's loss and every adapter gradient stood within a bound of the reference's. The bound is a fixed multiple of PyTorch's own single-precision error on the same step. This held with the compiled step and with the portable step.
- Only the first step is compared with the reference on a real model. Steps after the first are compared on a small test model alone.
- At our desk, on Qwen2.5-0.5B-Instruct, in one run: the first step's prompts, decoded completions, rewards and advantages equal the reference's, and its loss and every adapter gradient stood within the bound `tunix lora` is held to. PEFT loaded the written adapter strictly.
- A Linux archive built at our desk ran there, unpacked on its own with nothing else on `PATH`: `tunix --version`, a `Q4_K_M` quantize and a two-step `tunix lora` of SmolLM2-135M-Instruct, which took the compiled step and linked with the `ld.lld` in the archive.
- On one Mac, a macOS archive built ahead of the first release was installed with the install script and ran with nothing else on `PATH`: `tunix --version`, a `Q4_K_M` quantize of SmolLM2-135M-Instruct that wrote the same file, byte for byte, as the Linux archive built with it, and a short `tunix lora` and a short `tunix grpo` on Qwen2.5-0.5B-Instruct, each of which trained on the GPU and wrote its adapter.
- That Mac has Apple's developer tools installed; a Mac without them was not checked. No gradient was compared with a reference in the archive's runs: the other Mac checks above ran on builds made on that Mac.

## Docs, for humans and agents

The [docs](docs/index.md) are plain Markdown, one task per page: [install](docs/install.md), [quantize](docs/quantize.md), [lora](docs/lora.md), [grpo](docs/grpo.md), [what was verified](docs/verified.md). Agents can start at [caldrix.ai/llms.txt](https://caldrix.ai/llms.txt).

## License

You may use tunix free of charge, including for work, as one person on a single system; deploying it for many users needs a licence (see [LICENSE.md](LICENSE.md)).

## Bugs and security

File bugs as [issues](https://github.com/caldrix-ai/tunix/issues/new/choose) and include `tunix --version` output. Report security issues privately: see [SECURITY.md](SECURITY.md).
