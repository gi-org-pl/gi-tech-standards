# Pull requests and versions

Every backend pull request is squashed into one commit on `main`, and merging it releases a new version. The title of
the pull request names that commit and decides that version, so nobody changes the version by hand.

## Titles

> **#1. The title of a backend pull request MUST be a
> [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/).**
>
> The title starts with a lowercase type, an optional scope in brackets and a `!` for a breaking change, then a colon,
> a space and a description in the present simple tense:
>
> - `feat: Add the results export`
> - `fix(auth): Reject expired tokens`
> - `feat(api)!: Drop the v1 result endpoints`
>
> The types are `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style` and `test`. The
> `version` check fails on any other title, and passes again as soon as the title is fixed. Dependabot titles get the
> `chore(deps):` type automatically.
>
> This also applies to the repositories of our actions, where the title decides the next release of the action (see
> [CI/CD](../tools/CI_CD.md#creating-actions), rule #8).

> **#2. A pull request MUST be squash-merged under its title, and SHOULD hold one feature or one fix.**
>
> Squashing turns the whole pull request into one commit on `main`, named after its title. The history of `main` then
> reads as a list of features and fixes, and each of them can be released, found and reverted on its own. Our
> repositories allow only squash merges. Put unrelated changes into separate pull requests. Commit messages on the
> branch do not reach `main`.

## Versions

> **#1. The version in `package.json` MUST NOT be changed by hand. The `version` check sets it from the title.**
>
> On every push, the `version` workflow runs [bump-version-action](https://github.com/gi-org-pl/bump-version-action).
> It sets the version one step above the version on `main`, and commits it to the pull request branch:
>
> | Title                                                                                  | Part  | `1.4.2` becomes |
> |----------------------------------------------------------------------------------------|-------|-----------------|
> | `feat: …` or `feat(scope): …`                                                          | minor | `1.5.0`         |
> | any type with `!` before the colon, such as `feat!: …` or `fix(api)!: …`               | major | `2.0.0`         |
> | `build`, `chore`, `ci`, `docs`, `fix`, `perf`, `refactor`, `revert`, `style` or `test` | patch | `1.4.3`         |
>
> The part is always counted from `main`, so changing a title from `feat` to `fix` moves the version back. Use `!`
> only for a breaking change, such as a removed or renamed field of an API. Merging to `main` tags and releases the
> version in `package.json`, so a version set by hand would sooner or later be one that was already released.

> **#2. Every backend repository with a version in `package.json` MUST have the `version.yaml` and
> `update-pull-requests.yaml` workflows.**
>
> Every merge to `main` changes the version there, so every other open pull request conflicts on the version line.
> `update-pull-requests.yaml` runs after each merge, merges `main` into every open pull request and sets its version
> again. Pull before you push to a pull request branch, because the bot may have pushed to it. As after any push, the
> pull request then needs a fresh approval.
>
> Both workflows use the version bump GitHub App. Its credentials are organization secrets, which a repository can read
> only when it is listed in the configuration of the organization, so ask an admin to add a new repository (see
> [Repository settings](../../github/REPOSITORY_SETTINGS.md)). Copy both workflows from the
> [example in bump-version-action](https://github.com/gi-org-pl/bump-version-action#example-workflow).
