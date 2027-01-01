# Contributing to Phoexnip

## Propose a change

- Open an issue to discuss a substantial change before starting work.
- Keep each pull request focused on one change.
- Update or add module docs (`@moduledoc`, `@doc`) when behaviour changes.
- Explain why the change is needed in the commit message and pull request.

## Run the checks

Follow the [development guide](development.md) to install the tools and prepare a local database.

Run `mix test` for the test suite and `mix sobelow` for the security checks. Run `mix docs` to generate the documentation in `doc/`. The template currently has no `test/` directory. Add tests for the behaviour you introduce.

## Style

- Follow established patterns and naming in the codebase.
- Prefer explicit typespecs and descriptive `@moduledoc`s.
- Keep controllers small and put application logic in contexts or services.

## Security and secrets

- Do not commit secrets. Use environment variables and `runtime.exs`.
- If you see hard-coded demo values, replace them in your deployment.

## Release notes

- If your change affects users or the API, describe it in the pull request. Include any migration or upgrade steps.
