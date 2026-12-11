# Train a LoRA adapter

`tunix lora` trains a LoRA adapter on your examples and writes it in the two files PEFT writes, so PEFT loads it and `caldrix run` runs it.

```sh
tunix lora HuggingFaceTB/SmolLM2-135M-Instruct --data examples.jsonl -o my-adapter
caldrix run my-adapter
```

```text
tunix lora <model> --data <file.jsonl> -o <directory>
    [--columns <role>=<column>[,...]] [--limit <n>] [--subset <name>] [--split <name>]
    [--rank 8] [--alpha 16] [--target q_proj,v_proj]
    [--epochs 3 | --steps <n>] [--batch 4] [--lr 2e-4] [--schedule linear|constant] [--warmup 0]
    [--weight-decay 0] [--clip 1.0] [--max-len 512] [--seed 0] [--no-shuffle] [--from <adapter>]
    [--threads <n>] [--portable]
```

## The model

`<model>` is a Hugging Face repo, `owner/name` or `owner/name@revision`, or an alias: a Llama, Qwen2 or Qwen3 decoder, dense or a bitsandbytes nf4 checkpoint. An nf4 base is dequantized when it is loaded and stays frozen, as in QLoRA. Any other model is refused by name.

## The examples

`--data` names a JSONL file, a Parquet file, or a dataset on Hugging Face.

### A JSONL file

One example per line, in one of two shapes:

```json
{"text": "The capital of France is Paris."}
{"messages": [{"role": "user", "content": "Capital of France?"}, {"role": "assistant", "content": "Paris."}]}
```

A `text` example is encoded with the tokenizer's special tokens and no end token is appended, so a text that should teach the model to stop carries its own end token or uses the `messages` shape. A `messages` example is rendered by the model's chat template. An example longer than `--max-len` tokens is cut to it. A line tunix cannot read is refused with its line number.

### A Parquet file

A file whose name ends `.parquet` is read as a table. tunix looks for one layout among its columns, by name and type:

- `messages`, a list of `role` and `content`: a conversation.
- `conversations`, a list of `from` and `value`: a conversation, where a speaker is `human` or `user`, `gpt` or `assistant`, or `system`.
- `text`: a text example.
- `instruction` with `output` or `response`, and `input` or `context` if present: a user turn (the instruction, then the input after a blank line when it is not empty) and the assistant's reply.
- `prompt` with `completion` or `response`: a user turn and the assistant's reply.

The other columns are not read. If the columns fit no layout, or more than one, tunix stops and lists what it found; `--columns` then names the columns to read: `text=<column>`, `messages=<column>`, or `prompt=<column>,response=<column>` with `input=<column>` and `system=<column>` if wanted.

tunix prints the layout and the columns it read. No row is skipped: an empty value in a column it reads, or a speaker it does not know, is refused with the row's number. `--limit <n>` reads only the first `n` rows. tunix reads a Parquet file whose pages are not compressed or are compressed with Snappy, Zstandard or gzip, in either page version and in the plain, dictionary, run-length and delta encodings. A file that uses another part of the format (Brotli, LZ4 or LZO compression, the byte-stream-split encoding, encryption) is refused by name. [What was verified](verified.md#datasets) says what each of these was checked on.

### A dataset on Hugging Face

```sh
tunix lora HuggingFaceTB/SmolLM2-135M-Instruct --data hf:yahma/alpaca-cleaned --limit 1000 -o my-adapter
```

`--data hf:<owner>/<name>` reads the Parquet files Hugging Face converts a public dataset to; a dataset it has not converted is refused. Without the `hf:` prefix a value is always a file on your machine, never a request.

- A dataset with several subsets needs `--subset <name>`, unless one is named `default`.
- The split is `train`, or the only one; `--split <name>` names another. A split that Hugging Face converted only in part is read only when `--split` names it, and tunix says so in the line it prints.
- tunix downloads the split's files into the Hugging Face cache and checks each against the checksum Hugging Face lists for it. A second run downloads nothing and checks the files in the cache again. A split of more than 4 GiB is refused unless `--limit` is given; with `--limit`, tunix downloads only the files that hold the rows it reads.
- Every file of the split must give the same layout, found or named with `--columns` as for a Parquet file.
- tunix prints the dataset's commit, as `hf:<owner>/<name>@<commit>`. A dataset can change; `--data hf:<owner>/<name>@<commit>` reads that commit again.
- A gated or private dataset needs `HF_TOKEN`. With `HF_HUB_OFFLINE` set, a dataset on Hugging Face is refused.

The dataset is read and checked before the model is downloaded. Its name, subset and split go to Hugging Face; nothing else does. [What was verified](verified.md#datasets) names the datasets this was checked on.

At most 1,000,000 examples and 1 GiB of text are read from any of the three.

## Options

- `--columns`, `--limit`, `--subset`, `--split`: which columns, rows and part of a dataset are read, as [the examples](#the-examples) describes.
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

