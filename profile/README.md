<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="meadowboard-logo-dark.svg">
    <img src="meadowboard-logo-light.svg" alt="Meadowboard" width="320">
  </picture>
</p>

<p align="center">
  <strong>An open-source project tracker for teams where coding agents do much of the work.</strong><br>
  Agents and apps go through one public API and MCP. People supervise in a fast, local-first web client.
</p>

<p align="center">
  <a href="https://meadowboard.com">Website</a> ·
  <a href="https://github.com/meadowboard/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://hosted.weblate.org/engage/meadowboard/">Translate</a> ·
  <a href="https://github.com/meadowboard/.github/blob/main/CODE_OF_CONDUCT.md">Code of conduct</a> ·
  <a href="https://github.com/meadowboard/.github/blob/main/SECURITY.md">Security</a>
</p>

> [!WARNING]
> **Meadowboard isn't stable yet.** There is no supported release, and the API, the data model and everything built on them can still change in breaking ways from one commit to the next. Please don't trust it with work you can't afford to lose. Trying it out and telling us what breaks is very welcome.

## What we care about

- **One public API for everyone.** The web client, the MCP server and every app use the same API, event stream and sync protocol. There is no private back door.
- **Specs first.** Every contract is written down before it's built, and the SDKs are generated from it.
- **Local-first.** The web client keeps working offline and syncs when it reconnects.
- **Accessible and translated from the start.** WCAG 2.2 AA, with every string translatable and every date and number formatted for its locale.
- **All of it open source.** Apache License 2.0. No feature is held back for a paid edition.

## Repositories

| Repository | What's in it |
|---|---|
| [server](https://github.com/meadowboard/server) | Go backend, MCP server, and the specs that define every contract |
| [web](https://github.com/meadowboard/web) | The Vue 3 web client and its `sync-core`, `ui` and `app-bridge` packages |
| [sdk-go](https://github.com/meadowboard/sdk-go) · [sdk-js](https://github.com/meadowboard/sdk-js) | Go and TypeScript SDKs, generated from the specs |
| [app-github](https://github.com/meadowboard/app-github) · [app-forgejo](https://github.com/meadowboard/app-forgejo) | Two-way issue sync and pull request links for GitHub and Forgejo |
| [app-triage](https://github.com/meadowboard/app-triage) | Duplicate and label suggestions for new items, reviewed by a person |

## Get involved

Pick the repository closest to what you want to change and start with its README: each one has a quick start and a short list of ways in. Not sure where something belongs? Open an issue in [server](https://github.com/meadowboard/server/issues/new) or write to hi@meadowboard.com.
