# Contributing to Meadowboard

Thanks for your interest. Meadowboard is pre-alpha, so expect things to move quickly.

This is the default guide for every repository in the `meadowboard` organisation. A repository with its own `CONTRIBUTING.md` uses that one instead.

## How changes are made

- Read the repository's `AGENTS.md` first. Its rules apply to people and coding agents alike.
- Contract changes (API, events, mutations, app manifest, sync) start in `specs/` in [meadowboard/server](https://github.com/meadowboard/server).
- One logical change per pull request, small enough to review in 15 minutes.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/).
- For anything larger than a small fix, open an issue first so we can agree on the approach.

## Developer Certificate of Origin

Meadowboard uses the [Developer Certificate of Origin](https://developercertificate.org/) instead of a CLA. You keep your copyright and license your contribution under the Apache License 2.0.

Sign off every commit:

```sh
git commit -s
```

This adds `Signed-off-by: Your Name <you@example.com>` and certifies that you have the right to submit the change under the project's license.

Much of Meadowboard is written by coding agents under a maintainer's direction. Agents never sign off on a person's behalf. A maintainer reviews every agent pull request and squash-merges it on GitHub, which adds the maintainer's `Signed-off-by:`.

## Code of conduct

Everyone taking part in Meadowboard follows our [code of conduct](CODE_OF_CONDUCT.md).

## Reporting security issues

Never in public issues or pull requests. See [`SECURITY.md`](SECURITY.md).
