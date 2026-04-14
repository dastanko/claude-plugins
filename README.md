# dastanko-plugins

Personal Claude Code plugin marketplace.

## Add the marketplace

```
/plugin marketplace add dastanko/claude-plugins
```

## Plugins

| Plugin | Description |
|--------|-------------|
| [`telegram`](./plugins/telegram) | Telegram bridge with auto Whisper voice transcription, access control, photo/file inbox. Fork of `anthropics/claude-plugins-public` telegram plugin. |

## Install a plugin

```
/plugin install <name>@dastanko-plugins
```

For example:

```
/plugin install telegram@dastanko-plugins
```

## License

Each plugin retains its upstream license. See the `LICENSE` and `NOTICE` files inside each plugin directory.
