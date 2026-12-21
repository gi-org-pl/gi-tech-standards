# CI/CD

A pipeline has access to everything: the code, the secrets and the production servers. That is why the code that runs
in it has to be chosen as carefully as the code of the application itself.

Organization uses [GitHub Actions](https://github.com/features/actions) for all CI/CD pipelines. Workflows are kept in
the `.github/workflows/` directory of each repository.

## Using actions

An action is a ready-made step that a workflow can use, like `actions/checkout` that checks out the repository.

> **#1. Workflows MUST use only official actions published by GitHub or big, well-known companies, or our own
> actions.**
>
> An action is someone else's code, and it runs with access to our code and secrets. Some of our jobs run on
> self-hosted runners, on machines owned by the organization, like the GI Mac mini. Every action in a job can read the
> code, the secrets passed to the job and the GitHub token, and it can reach everything the runner can reach.
>
> Actions that can be used:
>
> - actions published by GitHub: `actions/*`, such as `actions/checkout` or `actions/setup-node`,
> - actions published by the company behind the tool, such as `docker/*`, `aws-actions/*` or `opentofu/*`,
> - our own actions: `gi-org-pl/*`.

> **#2. Actions published by individual developers or small vendors MUST NOT be used.**
>
> Even a popular action with thousands of stars is often maintained by one person, and one bad release is enough to
> run anything on our machines. In March 2025 the `tj-actions/changed-files` action, used in over 23,000
> repositories, was taken over and printed the secrets of its users into the job logs.
>
> If there is no official action for the job, create our own. Most of them are a few lines of shell anyway.

> **#3. Before using an action of a company that is not listed above, a developer MUST have approval from the
> _Engineering_ team.**
>
> Do not feel anxious to ask. Usually it takes one message to get the answer.

> **#4. Actions in jobs that run on our self-hosted runners MUST be pinned to a full commit SHA. All other actions
> SHOULD be pinned to a full commit SHA too.**
>
> A tag, like `v6`, can be moved to any other commit by whoever controls the action repository. That is how the
> `tj-actions/changed-files` attack worked: existing tags were moved to a malicious commit, and every workflow that used
> a tag ran it. A commit SHA cannot be moved.
>
> Put the version in a comment after the SHA, so the reader knows what it is. Dependabot updates both:
>
> ```yaml
> - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
> ```
>
> The same applies to actions used inside our own composite actions, as they run on the same runner. Pinning our action
> by SHA does not pin what it uses by tag.

## Creating actions

When the same steps are copied between repositories, or there is no official action for the job, organization creates
its own action. Take a look at the existing ones before creating a new one:

- [bump-version-action](https://github.com/gi-org-pl/bump-version-action)
- [check-api-breaking-changes-action](https://github.com/gi-org-pl/check-api-breaking-changes-action)
- [check-crlf-action](https://github.com/gi-org-pl/check-crlf-action)
- [check-file-permissions-action](https://github.com/gi-org-pl/check-file-permissions-action)
- [check-version-action](https://github.com/gi-org-pl/check-version-action)
- [release-action](https://github.com/gi-org-pl/release-action)
- [report-tofu-plan-action](https://github.com/gi-org-pl/report-tofu-plan-action)

Each action repository is structured in the same way:

```shell
.
├── .github/
│   ├── workflows/
│   │   ├── release.yaml
│   │   ├── test.yaml
│   │   └── version.yaml
│   └── CODEOWNERS
├── .gitignore
├── action.yaml
├── check-version.sh
├── LICENSE
└── README.md
```

In the structure as above, each file serves its own purpose:

- `.github/workflows/release.yaml` releases the next version of the action on merge to `main` (see rule #8),
- `.github/workflows/test.yaml` runs the tests of the action on every pull request,
- `.github/workflows/version.yaml` checks the title of every pull request and shows the version it would release (see
  rule #8),
- `.github/CODEOWNERS` assigns all files to the `@gi-org-pl/admins` team,
- `action.yaml` defines the action: its name, description, inputs and steps,
- `check-version.sh` is the script with the logic, named after the action,
- `LICENSE` contains the MIT license,
- `README.md` describes how to use the action.

> **#1. Each action MUST be kept in a separate, public repository in the `gi-org-pl` organization.**
>
> One repository, one action. This way each action has its own versions, README and issues. Public actions can be used
> by all our projects, also the private ones, without any additional access settings.

> **#2. Action repository name MUST be in lowercase kebab-case and MUST end with `-action`.**
>
> Name should tell what the action does, examples:
>
> - `check-version-action`
> - `report-tofu-plan-action`

> **#3. Actions MUST NOT contain any secrets or configuration of our infrastructure.**
>
> Remember that the repository is public. Tokens, URLs and other values are passed by the workflow as inputs.

> **#4. Composite actions SHOULD be used.**
>
> Steps are defined in `action.yaml` with `using: composite`, and the logic is kept in one shell script next to it.
> If shell is not enough, for example to call the GitHub API, write the script in JavaScript and run it with
> `actions/github-script`. This way there is no build step, and no `node_modules` or `dist` directory in the repository.
>
> - [Shell script example (check-version-action)](https://github.com/gi-org-pl/check-version-action/blob/main/action.yaml)
> - [JavaScript example (report-tofu-plan-action)](https://github.com/gi-org-pl/report-tofu-plan-action/blob/main/action.yaml)

> **#5. Action MUST be defined in `action.yaml` file, not in `action.yml`.**
>
> Definition MUST contain `name`, `description`, `author: gi-org-pl` and a description of each input. If a description
> contains a colon, put it in quotes, otherwise GitHub fails to load the whole action.

> **#6. README MUST describe the requirements, usage, inputs and an example workflow.**
>
> [See README of check-version-action](https://github.com/gi-org-pl/check-version-action/blob/main/README.md).

> **#7. Action SHOULD be tested in its own repository.**
>
> The best test is to run the action for real. Test workflow in the action repository uses the action with
> `uses: ./`, so every pull request is checked before anything is released.
>
> [See test workflow of report-tofu-plan-action](https://github.com/gi-org-pl/report-tofu-plan-action/blob/main/.github/workflows/test.yaml).

> **#8. Action MUST be released with two tags: full version `v1.2.3` and major version `v1`.**
>
> Projects pin the commit of a full version, for example
> `gi-org-pl/check-version-action@<commit SHA> # v1.2.3` (see [Using actions](#using-actions), rule #4), and
> Dependabot opens a pull request when a new version is released. Each full version gets its own GitHub release, and the
> major tag points at the newest full version, for the workflows that still use tags.
>
> Versions are released by the `release.yaml` workflow with [release-action](https://github.com/gi-org-pl/release-action),
> not by hand. Every merge to `main` that changes the action releases the next version, and the title of the pull
> request picks it, as for every backend pull request
> (see [Pull requests and versions](../conventions/PULL_REQUESTS.md)): `feat` releases a minor version, a `!` before
> the colon a major version, and every other type a patch version. The `version.yaml` workflow runs release-action in
> a dry run on every pull request, so a title that is not a Conventional Commit fails before the merge, and a valid one
> shows the version it will release.
>
> [See release and version workflows of check-version-action](https://github.com/gi-org-pl/check-version-action/tree/main/.github/workflows).
>
> A breaking change, like a removed or renamed input, MUST be released as a new major version (`v2`), so its pull
> request title has a `!`, for example `feat!: Rename the token input`.
>
> To release without a pull request, run the workflow by hand and choose the part of the version to increase:
>
> ```shell
> gh workflow run release.yaml -f bump=minor
> ```

> **#9. Action MUST be licensed under the MIT license.**
>
> `LICENSE` file MUST contain the full license text, with `Fundacja Generacja Innowacja` as the copyright holder.

Read more about GitHub Actions:

- [GitHub Actions (official docs)](https://docs.github.com/en/actions)
- [Creating a composite action](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)
- [Metadata syntax for actions](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax)
- [Secure use of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
