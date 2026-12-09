# Quantize a model

`tunix quantize` turns a model into one GGUF file at the recipe you name. The file is written to be the one llama.cpp's own converter and quantizer write for that model and recipe; [verified.md](verified.md) says on which models and recipes that was checked, and the one known exception.

```sh
tunix quantize HuggingFaceTB/SmolLM2-135M-Instruct --to Q4_K_M
```

```text
tunix quantize <model> --to <recipe> [--imatrix <file>] [-o <file>] [--overwrite] [--stream]
```

## The model

`<model>` is one of:

- a Hugging Face repo, `owner/name` or `owner/name@revision`, holding safetensors weights;
- a model directory on disk, laid out as such a repo;
- a dense GGUF file, which is quantized without converting.

The architectures taken are Llama, Qwen2, Qwen3 and Qwen3.5, the last with or without experts. A repo of another architecture is refused by name before its weights are downloaded.

A LoRA adapter repo is folded into its base first, and a bitsandbytes nf4 repo is dequantized first; the file is named after the repo you asked for, and one line says what it was made from.

## The recipe

`--to` names the recipe:

- `Q8_0`, `Q6_K`, `Q5_K_M`, `Q5_K_S`, `Q5_1`, `Q5_0`, `Q4_K_M`, `Q4_K_S`, `Q4_1`, `Q4_0`
- `IQ4_NL`, `IQ4_XS`, `Q3_K_L`, `Q3_K_M`, `Q3_K_S`, `IQ3_M`, `IQ3_S`, `IQ3_XS`, `IQ3_XXS`
- `Q2_K`, `Q2_K_S`, `IQ2_M`, `IQ2_S`, `IQ2_XS`, `IQ2_XXS`, `IQ1_M`, `IQ1_S`
- `TQ2_0`, `TQ1_0`, `Q1_0`, `MXFP4_MOE`
- `F32`, the converted file without quantizing.

`--imatrix` takes an importance matrix, a GGUF file as llama.cpp's `llama-imatrix` writes it, and weighs the recipe's encoding by it. `Q2_K_S`, `IQ3_XS`, `IQ3_XXS`, `IQ2_M`, `IQ2_S`, `IQ2_XS`, `IQ2_XXS`, `IQ1_M` and `IQ1_S` need one and are refused without it.

## What is written

The file goes to `./<model name>-<recipe>.gguf`, or to the path `-o` names. An existing file is kept unless you pass `--overwrite`. tunix writes a `.partial` file beside the output, reads it back as Caldrix would, and renames it into place only when that read succeeds.

The last line tells you how to run the file with `caldrix run`, or says by name what Caldrix does not read in it yet. Not every recipe's file runs in Caldrix on every backend.

## Streaming from Hugging Face

With `--stream`, tunix reads each weight file of a Hugging Face repo once, as the output is written, and keeps no copy of the model on disk. It checks each file against the sha256 the repo lists for it, and writes the same file as without `--stream`.

`--stream` takes neither `--imatrix` nor a recipe that needs one, and refuses an adapter repo, an nf4 repo and a weight file the repo lists no sha256 for.

## Refused by name

- a GGUF file on Hugging Face and an Ollama model;
- `F16` and `BF16` output;
- `--imatrix` with `--to F32`;
- `--to F32` for Qwen3.5, a file Caldrix could not read back;
- for a Qwen3.5 with experts whose layout the K recipes' blocks would split, `Q4_K_M`, `Q6_K` and the other K recipes.
