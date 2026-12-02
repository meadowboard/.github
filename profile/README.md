<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="meadowboard-logo-dark.svg">
    <img src="meadowboard-logo-light.svg" alt="Meadowboard" width="360">
  </picture>
</p>

<p align="center">An open-source, agent-native project tracker.</p>

Meadowboard is a project tracker built for teams where coding agents do much of the work. Agents and apps work through one public API and an MCP server, and people supervise in a fast, accessible, local-first web client.

> **Pre-alpha.** Meadowboard is in early development. Nothing is usable yet, and there is no release.

## What we are building towards

- **One public API for everyone.** The web client, the MCP server and every app use the same public API, event stream and sync protocol. There is no private API.
- **Specs first.** Every contract (the API, events, mutations, the app manifest and the sync protocol) is written as a spec before it is implemented, and the SDKs are generated from it.
- **Local-first.** The web client keeps working offline and syncs when it reconnects.
- **Accessible and localised from the start.** The goal is WCAG 2.2 AA, with translatable text and locale-aware formatting throughout.
- **Open source, all of it.** Apache License 2.0. No feature is held back for a paid edition.

## Repositories

| Repository | What's in it |
|---|---|
| [server](https://github.com/meadowboard/server) | Go backend, MCP server, and the specs that define every contract |
| [web](https://github.com/meadowboard/web) | Vue 3 web client and its `sync-core`, `ui` and `app-bridge` packages |
| [sdk-go](https://github.com/meadowboard/sdk-go) | Go SDK, generated from the specs |
| [sdk-js](https://github.com/meadowboard/sdk-js) | TypeScript SDK (`@meadowboard/sdk`), generated from the specs |

## Get involved

Read the [contributing guide](https://github.com/meadowboard/.github/blob/main/CONTRIBUTING.md) and our [code of conduct](https://github.com/meadowboard/.github/blob/main/CODE_OF_CONDUCT.md). Report security issues privately, as described in the [security policy](https://github.com/meadowboard/.github/blob/main/SECURITY.md).
