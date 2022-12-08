# Bundle Files Guide

## Key

- `[CONFIG]` - User configurable
- `[BUNDLE]` - Produced by Webpack bundle

## Guide

| KEY        | FILE            | Purpose                                                |
| ---------- | --------------- | ------------------------------------------------------ |
| `[CONFIG]` | `uv.config.js`  |
| `[CONFIG]` | `sw.js`         | Stock service worker handler that imports Ultraviolet. |
| `[BUNDLE]` | `uv.bundle.js`  | Compiled modules that Ultraviolet is dependant on      |
| `[BUNDLE]` | `uv.handler.js` | Ultraviolet runtime library                            |
| `[BUNDLE]` | `uv.client.js`  | Ultraviolet's in-page runtime                          |
| `[BUNDLE]` | `uv.sw.js`      | Ultraviolet's service worker library                   |
