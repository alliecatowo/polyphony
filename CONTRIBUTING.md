# Contributing

Thanks for wanting to help. Here is the short version.

1. **Open an issue first.** Describe the bug or idea so we can agree on the approach before you spend time on code.
2. **Keep pull requests small.** One change per PR is easier to review and faster to merge.
3. **Use conventional commits.** For example `fix: handle empty input` or `feat: add dark mode`. PR titles should follow the same style.
4. **Run the project's checks** (tests, lint, type checks) before you push. See [Development](#development) below.
5. **Be kind.** Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Found a security problem? Please do not open a public issue. See [SECURITY.md](SECURITY.md).

## Development

The Elixir app lives in `elixir/`. Erlang and Elixir are pinned in `elixir/mise.toml`.

```bash
cd elixir
mise trust
mise install
mise exec -- mix setup
mise exec -- mix build
```

Before you push, run the same check as CI (`make-all`):

```bash
mise exec -- make all    # setup, build, format check, lint, tests with coverage, dialyzer
```

Individual targets are also available: `make fmt`, `make fmt-check`, `make lint`, `make test`, `make coverage` and `make dialyzer`.

Pull request descriptions are checked by the `pr-description-lint` workflow: fill in every section of the [pull request template](.github/pull_request_template.md) and remove its `<!-- -->` comments. You can check a description locally with `mise exec -- mix pr_body.check --file <path>` from `elixir/`.

By contributing, you agree that your contribution is licensed under the same license as the repository, the [Apache License 2.0](LICENSE).
