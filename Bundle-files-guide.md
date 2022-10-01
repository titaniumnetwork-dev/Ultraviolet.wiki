# Bundle files guide

## Key

- `[CONFIG]` - User configurable
- `[BUNDLE]` - Produced by Webpack bundle

## Guide

| KEY        | FILE            | Purpose                                                |
| ---------- | --------------- | ------------------------------------------------------ |
| `[CONFIG]` | `uv.config.js`  |
| `[CONFIG]` | `sw.js`         | Stock service worker handler that imports Ultraviolet. |
| `[BUNDLE]` | `uv.bundle.js`  | Compiled modules that Ultraviolet is dependant on      |
| `[BUNDLE]` | `uv.handler.js` | Ultraviolet's injected runtime                         |
| `[BUNDLE]` | `uv.sw.js`      | Ultraviolet's service worker library                   |
