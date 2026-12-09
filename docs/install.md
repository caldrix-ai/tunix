# Install tunix

One line installs tunix.

```sh
curl -fsSL https://caldrix.ai/install-tunix.sh | sh
```

The first tunix release is not published yet. Until it is, the installer prints the first refusal under [Refusals](#refusals) and installs nothing.

tunix goes to `~/.local/bin`. To install somewhere else, pass `--prefix`:

```sh
curl -fsSL https://caldrix.ai/install-tunix.sh | sh -s -- --prefix ~/bin
```

The installer never uses `sudo`. It prints the `PATH` line to add when the prefix is not on `PATH` yet, then `tunix --version`.

## What it writes

The installer writes a directory and a link into the prefix, and nothing anywhere else:

- `.tunix/`, a directory holding the `tunix` binary and, on Linux, the linker it uses for its training step, `ld.lld`.
- `tunix`, a link to `.tunix/tunix`.

tunix keeps its linker in a directory of its own so that it never replaces the `ld.lld` Caldrix installs beside `caldrix` in the same prefix. The two can be installed in either order.

A second install replaces the directory as a whole. A file named `tunix` already in the prefix, or a link of that name that points somewhere else, is replaced by the link, and the installer says so.

## Platforms

- Linux x86_64 with glibc 2.38 or newer.
- macOS 14.0 or newer on Apple silicon.

Every other platform is refused, and so is a Linux host without glibc or with an older one.

## Checksums

Each release archive comes with a `.sha256` file. The installer checks the archive against it, then checks the unpacked files against the `SHA256SUMS` inside the archive. It uses `sha256sum`, or `shasum` on macOS, and refuses when neither is installed. Both checksums come from the same release as the archive, so they catch a damaged download and nothing more.

## Refusals

The installer prints each refusal on one line to stderr and exits `1`. Each quoted message is a constant part of the line; a path, a version or a URL varies.

> `no tunix release is published yet; nothing was installed`

GitHub lists no tunix release.

> `has no archive for`

The release exists and holds no archive for this platform.

> `is not a supported platform; tunix ships for Linux x86_64 and macOS on Apple silicon`

> `is below the floor`

> `this host does not appear to use glibc (ldd --version gave no glibc version)`

> `this Mac runs macOS 13.6, below the macOS 14.0 that tunix needs`

> `could not read this Mac's macOS version (sw_vers -productVersion)`

The platform is not one of the two above, its glibc or macOS is older than the floor, or the installer could not read the version. Nothing is downloaded.

> `, an error that is not a missing release; nothing was installed; try again in a few minutes`

GitHub answered with a rate limit or a server error. It does not mean that no release exists.

> `could not reach`

> `could not resolve the latest release version (got '...')`

> `could not download`

> `could not read`

The network failed, or GitHub answered with something that is not a release. Nothing was installed.

> `neither sha256sum nor shasum is installed, so the download cannot be verified`

> `the download's checksum does not match`

> `the archive's files do not match the checksums in its SHA256SUMS; nothing was installed`

> `the archive holds no tunix; nothing was installed`

> `the archive holds no ld.lld, which tunix needs on Linux; nothing was installed`

No checksum tool is installed, the download is damaged or was altered, or the archive lacks a file tunix needs.

> `exists and is not a directory; move it away and run this again; nothing was installed`

> `is a directory; move it away and run this again; nothing was installed`

The prefix holds a `.tunix` that is not a directory, or a directory named `tunix`. The installer does not remove either.

> `could not make`

> `could not enter`

> `could not write to`

The prefix cannot be made or written, for example a directory you do not own. An earlier install in it stays as it was.

> `and does not run on this machine (tunix --version failed)`

tunix was installed and its first run failed; the line before this one is what tunix or the system printed. The files stay in the prefix, and [uninstalling](#where-data-lives-and-uninstalling) removes them.

> `unknown option --yes (the only option is --prefix DIR)`

> `--prefix needs a directory`

The only option is `--prefix DIR`.

## Where data lives and uninstalling

To uninstall, remove the link and the directory:

```sh
rm ~/.local/bin/tunix
rm -r ~/.local/bin/.tunix
```

Models tunix downloads stay in the Hugging Face cache, the one Caldrix reads too, and the weights it folds or dequantizes from an adapter or nf4 repo stay in the Caldrix cache. Removing tunix leaves both in place.
