# fedesignal-clis

Release-only repository: linux-x64 builds of the free [Printing Press](https://github.com/mvanhorn/printing-press-library)
CLIs (arXiv, Techmeme, Yahoo Finance) that the FedeSignal engine shells out to.

The binaries are built from public source at the pinned commits listed in each release, with
`CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w"`. The consuming build verifies every
file against SHA-256 checksums kept in its own repository and refuses anything that does not match.

No source code or secrets live here.
