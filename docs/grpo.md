# Train with rewards

`tunix grpo` trains a LoRA adapter from rewards instead of examples. For each prompt it samples a group of completions from the model, scores each against the prompt's answer, and moves the adapter toward the completions that scored above their group. The method is GRPO, as TRL's trainer implements it.

```sh
tunix grpo Qwen/Qwen2.5-0.5B-Instruct --data prompts.jsonl --reward number -o my-adapter
caldrix run my-adapter
```

```text
tunix grpo <model> --data <prompts.jsonl> --reward <kind>[,<kind>] -o <directory>
    [--columns <role>=<column>[,...]] [--limit <n>] [--subset <name>] [--split <name>]
    [--group 8] [--batch 4] [--max-new 256] [--temperature 1.0] [--beta 0]
    [--rank 8] [--alpha 16] [--target q_proj,v_proj]
    [--epochs 3 | --steps <n>] [--lr 1e-6] [--schedule linear|constant] [--warmup 0]
    [--weight-decay 0] [--clip 1.0] [--seed 0] [--no-shuffle] [--from <adapter>]
    [--threads <n>] [--portable]
```

## The model

`<model>` is what [`tunix lora`](lora.md#the-model) takes: a Hugging Face repo or an alias, a Llama, Qwen2 or Qwen3 decoder.

## The prompts

`--data` names a JSONL file with one prompt per line and its answer, in one of two shapes, one shape per file:

```json
{"prompt": "What is 17 + 25? Answer with a number.", "answer": "42"}
{"messages": [{"role": "user", "content": "What is 17 + 25?"}], "answer": "42"}
```

A `messages` prompt is rendered by the model's chat template with the reply's opening added.

`--data` also takes a Parquet file or a dataset on Hugging Face (`--data hf:<owner>/<name>`), read as [`tunix lora`](lora.md#the-examples) reads them, with `--limit`, `--subset` and `--split`. The layouts are the two with an answer: `prompt` or `question` with `answer`, or `messages` (a list of `role` and `content`) with `answer`; the answer is text or a number. A whole number is written in decimal. A number with a fraction is written with the fewest digits that read back to the same number and always with a decimal point (`4.0`, `0.1`); one that is very large or very small is written with an exponent (`1e+16`, `1e-05`), which the `number` reward does not read, so that row is refused. A value that is no number (NaN or an infinity) is refused with the row's number. A dataset whose columns have other names needs `--columns prompt=<column>,answer=<column>` (with `system=<column>` if wanted) or `--columns messages=<column>,answer=<column>`.

## Rewards

`--reward` names how a completion is scored. Each kind gives 1 or 0, and several kinds, comma-separated, are summed:

- `number`: the completion's last number equals the answer.
- `exact`: the completion, trimmed, equals the answer.
- `contains`: the answer appears in the completion.

## Options

- `--group`: completions sampled per prompt, at least 2. They are scored against each other.
- `--batch`: prompts per step.
- `--max-new`: the most tokens of a completion.
- `--temperature`: the sampling temperature.
- `--beta`: the weight of the pull back toward the starting model; `0` for none.
- `--from`: an adapter directory to continue. It is also what `--beta` pulls back toward.

The adapter's options (`--rank`, `--alpha`, `--target`), the optimizer's (`--epochs`, `--steps`, `--lr`, `--schedule`, `--warmup`, `--weight-decay`, `--clip`), `--seed`, `--no-shuffle` and `--threads` are [`tunix lora`'s](lora.md#options).

## What is written

As `tunix lora`: `-o` names a directory that must not exist, and tunix writes `adapter_config.json` and `adapter_model.safetensors` into it after reading the adapter back against its base.

## The training step

`tunix grpo` prints the same training step line as [`tunix lora`](lora.md#the-training-step). On a Mac it samples and trains on the GPU, and `--portable` is refused there by name.
