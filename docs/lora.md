# Train a LoRA adapter

`tunix lora` trains a LoRA adapter on your examples and writes it in the two files PEFT writes, so PEFT loads it and `caldrix run` runs it.

```sh
tunix lora HuggingFaceTB/SmolLM2-135M-Instruct --data examples.jsonl -o my-adapter
caldrix run my-adapter
```

```text
tunix lora <model> --data <file.jsonl> -o <directory>
    [--rank 8] [--alpha 16] [--target q_proj,v_proj]
    [--epochs 3 | --steps <n>] [--batch 4] [--lr 2e-4] [--schedule linear|constant] [--warmup 0]
    [--weight-decay 0] [--clip 1.0] [--max-len 512] [--seed 0] [--no-shuffle] [--from <adapter>]
    [--threads <n>] [--portable]
```

## The model

`<model>` is a Hugging Face repo, `owner/name` or `owner/name@revision`, or an alias: a Llama, Qwen2 or Qwen3 decoder, dense or a bitsandbytes nf4 checkpoint. An nf4 base is dequantized when it is loaded and stays frozen, as in QLoRA. Any other model is refused by name.

## The examples

`--data` names a JSONL file with one example per line, in one of two shapes:

```json
{"text": "The capital of France is Paris."}
{"messages": [{"role": "user", "content": "Capital of France?"}, {"role": "assistant", "content": "Paris."}]}
```

A `text` example is encoded with the tokenizer's special tokens and no end token is appended, so a text that should teach the model to stop carries its own end token or uses the `messages` shape. A `messages` example is rendered by the model's chat template. An example longer than `--max-len` tokens is cut to it. A line tunix cannot read is refused with its line number.

## Options

- `--rank`, `--alpha`: the adapter's rank and alpha. Its scale is alpha divided by rank.
- `--target`: the projections to adapt, comma-separated, from `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj` and `down_proj`.
- `--epochs`, `--steps`: how long to train, in whole passes over the examples or in optimizer steps.
- `--batch`: examples per step.
- `--lr`, `--schedule`, `--warmup`, `--weight-decay`: AdamW's learning rate, its schedule (`linear` rises over `--warmup` steps and then falls to zero; or `constant`) and its decoupled weight decay.
- `--clip`: the clip on the gradients' total norm; `0` for none.
- `--seed`: the adapter's initial values and the order of the shuffle. `--no-shuffle` keeps the examples in file order each epoch.
- `--from`: an adapter directory to continue training, with its rank, alpha and targets.
- `--threads`: the threads the work is split over. The default is every available one.
- `--portable`: train with the portable step, described below.

## What is written

`-o` names a directory that must not exist yet. tunix writes `adapter_config.json` and `adapter_model.safetensors` into it, reads the adapter back against its base, and only then moves the directory into place.

## The training step

tunix prints one line saying which training step it took:

- `training step: compiled (cpu lane, ...)` on Linux x86_64: a step compiled for this machine's processor.
- `training step: compiled (mac gpu, ...)` on a Mac: a step that runs on the Mac's GPU.
- `training step: portable (...)`, with the reason, when you pass `--portable` or the machine has no compiled step.

The portable step writes the same adapter bytes on every machine and is slower. On a Mac, a GPU step that fails to open stops the run and names `--portable`; tunix does not fall back silently.

