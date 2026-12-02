# paseo-provider-pig

A [Paseo](https://paseo.sh) provider plugin that adds [PiG](https://github.com/MichaelKinsy/PiG) as a coding agent provider through `pig-acp`.

## What It Ships

- **`components/paseo-provider-pig`**: Paseo plugin manifest (`paseo-plugin.json`), server provider implementation (`index.server.ts`, `server/`), icon, and unit/E2E tests (`test/`).

## Install

Requires Paseo `0.11.0+` with plugins enabled, plus `pig-acp` (`>=0.2.1`) and `pig` on `PATH`.

```bash
paseo plugin install /absolute/path/to/paseo-provider-pig/components/paseo-provider-pig
paseo plugin ls
paseo provider diagnostic pig
```

See `components/paseo-provider-pig/README.md` for configuration overrides and E2E testing instructions.

## Tests

Requires Node `22.18+` (or `24+`):

```bash
node --test components/paseo-provider-pig/test/*.test.mjs
```

## License

Licensed under the [MIT License](LICENSE).
