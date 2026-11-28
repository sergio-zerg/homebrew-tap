[English](README.md) | **Русский**

# homebrew-tap

Формулы [Homebrew](https://brew.sh) для инструментов [sergio-zerg](https://github.com/sergio-zerg). Их пишет
[GoReleaser](https://goreleaser.com) при каждом выпуске — вручную не правьте.

## sberdisk-bridge

Неофициальные инструменты для [СберДиска](https://sberdisk.ru) — [страница проекта](https://github.com/sergio-zerg/sberdisk-bridge).
Не связан со Сбербанком и оператором сервиса.

```sh
brew install --cask sergio-zerg/tap/sberdisk          # утилита и MCP-сервер: sberdisk, sberdisk-mcp
brew install --cask sergio-zerg/tap/rclone-sberdisk   # rclone с модулем СберДиска
```

Только macOS (это casks Homebrew). Linux и Windows: архивы в [выпусках](https://github.com/sergio-zerg/sberdisk-bridge/releases/latest). Бинарники не подписаны Apple; после установки формула снимает с них флаг карантина.
