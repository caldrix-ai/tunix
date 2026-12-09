# tunix quickstart

tunix is a command-line tool that makes models for Caldrix on your own machine. It quantizes a model into a GGUF file, trains a LoRA adapter from examples, and trains one from rewards. Nothing is sent anywhere: it downloads the model from Hugging Face and does the work locally.

Install tunix with one line, as [install.md](install.md) describes:

```sh
curl -fsSL https://caldrix.ai/install-tunix.sh | sh
```

The first tunix release is not published yet.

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

## All docs

- [Install](install.md): the one-line installer, what it writes, platforms, checksums and uninstalling.
- [Quantize a model](quantize.md): the models and recipes `tunix quantize` takes and the file it writes.
- [Train a LoRA adapter](lora.md): the examples file, the options and the adapter `tunix lora` writes.
- [Train with rewards](grpo.md): the prompts file, the rewards and the options of `tunix grpo`.
- [What was verified](verified.md): what each command was checked against, on which models and machines, and what was not checked.
