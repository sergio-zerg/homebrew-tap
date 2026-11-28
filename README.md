**English** | [Русский](README.ru.md)

# homebrew-tap

[Homebrew](https://brew.sh) casks for [sergio-zerg](https://github.com/sergio-zerg)'s tools. Casks are written by
[GoReleaser](https://goreleaser.com) on each release — do not edit them by hand.

## sberdisk-bridge

Unofficial tools for [SberDisk](https://sberdisk.ru) — [project page](https://github.com/sergio-zerg/sberdisk-bridge).
Not affiliated with SberBank or the operator of the service.

```sh
brew install --cask sergio-zerg/tap/sberdisk          # CLI and MCP server: sberdisk, sberdisk-mcp
brew install --cask sergio-zerg/tap/rclone-sberdisk   # rclone with the SberDisk backend
```

macOS only (Homebrew casks). Linux and Windows: archives in the [releases](https://github.com/sergio-zerg/sberdisk-bridge/releases/latest). The binaries are not signed by Apple; the casks remove the quarantine flag after install.
