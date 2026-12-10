# Changelog

Every tunix release, newest first. Each release's notes on GitHub are its section here.

## [Unreleased]

### Fixed

- On a Mac, `tunix grpo` no longer prints the diagnostic line starting `METALDIAG` before its first step.

## [0.1.0] - 2026-12-09

The first release. tunix makes models for Caldrix on your own machine: it quantizes a model into a GGUF file,
trains a LoRA adapter from examples, and trains one from rewards.

### Added

- `tunix quantize` turns a Llama, Qwen2, Qwen3 or Qwen3.5 model from Hugging Face or a directory into one GGUF
  file at the recipe you name, with or without an importance matrix.
- `tunix lora` trains a LoRA adapter on a file of examples and writes it in the two files PEFT writes.
- `tunix grpo` trains a LoRA adapter from rewards: it samples completions, scores them against each prompt's
  answer and trains on the scores.
- Release archives for Linux on x86_64 (glibc 2.38 or newer) and macOS 14.0 or newer on Apple silicon, installed
  with `curl -fsSL https://caldrix.ai/install-tunix.sh | sh`.

### What was verified

Each command was checked against a reference. [verified](docs/verified.md) lists every check and what was not
checked; no speed figure is given. In short:

- `tunix quantize` gave the reference's file on five real models under thirteen recipes at our desk; the other
  eighteen recipes are checked on small test models only.
- `tunix lora` and `tunix grpo`: the first training step stood within a bound of the reference's on real models,
  at our desk and on the GPU of one Mac. Steps after the first are compared on a small test model alone.
- The archives: the Linux one ran at our desk unpacked on its own. On one Mac, a macOS archive built ahead of this
  release was installed with the install script and ran `tunix --version`, a quantize that wrote the Linux
  archive's file byte for byte, and a short `tunix lora` and `tunix grpo` on the GPU. That Mac has Apple's
  developer tools installed; a Mac without them was not checked.

### Known limitations

- Where tunix's training steps were timed beside PEFT's, tunix took longer.
- On a Mac, `tunix grpo` prints one diagnostic line starting `METALDIAG` before its first step. It is harmless and
  will go in the next release.
- On a Mac, `tunix grpo` trains and samples on the GPU only; `--portable` is refused there.
