# fedesignal-clis

Prebuilt linux-x64 binaries of the [Printing Press](https://github.com/mvanhorn/printing-press-library) CLIs that the [FedeSignal](https://fedesignal.beer) research engine calls for free sources: arXiv, Techmeme, Yahoo Finance, News RSS and Digg.

This repository holds no source code and no secrets. It exists only to publish release assets, so the FedeSignal build can download small, verified binaries instead of keeping them in git or compiling Go on every deploy.

> [!NOTE]
> These builds are made for FedeSignal's Vercel functions. They are plain static Linux binaries and work elsewhere, but there is no support or stability promise outside that use.

## What's in a release

Latest: [`pp-clis-v2`](https://github.com/fcaramella/fedesignal-clis/releases/tag/pp-clis-v2)

| Binary | Source in printing-press-library | Commit |
|---|---|---|
| `arxiv-pp-cli` | `library/other/arxiv` | `b815f4c` |
| `techmeme-pp-cli` | `library/productivity/techmeme` | `943efbc` |
| `yahoo-finance-pp-cli` | `library/commerce/yahoo-finance` | `b815f4c` |
| `news-rss-pp-cli` | `library/media-and-entertainment/news-rss` | `cbe4e7b` |
| `digg-pp-cli` | `library/media-and-entertainment/digg` | `cbe4e7b` |

Each release also ships `SHA256SUMS`. Its notes list the full commit SHAs.

## How the binaries are built

Each CLI is checked out at its pinned commit and built as a static binary:

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o <name> ./cmd/<name>
```

The same commit and flags give you the same file, so you can rebuild one yourself and compare its checksum.

## How FedeSignal uses them

At build time FedeSignal reads a manifest with the release URL and the expected SHA-256 of every binary. It downloads each file from the release and compares the hash. A mismatch fails the build, so a changed or replaced asset is never deployed.

> [!IMPORTANT]
> A published release is never modified. New builds always go into a new release (`pp-clis-v3`, ...), and the consumer switches to it by updating its manifest.

## Verify a download

```bash
gh release download pp-clis-v2 -R fcaramella/fedesignal-clis
sha256sum -c SHA256SUMS
```

On macOS, use `shasum -a 256 -c SHA256SUMS`.

## Credits

The CLIs are written and maintained by the [printing-press-library](https://github.com/mvanhorn/printing-press-library) authors and distributed under the Apache License 2.0. This repository only redistributes unmodified builds of that source.
