# Run Phoexnip locally

Run the commands from the project root. Use the tool versions in [mise.toml](../mise.toml). If your shell picks a system tool, prefix that command with `mise exec --`.

## Prepare PostgreSQL

Run `mise install` and check the [development database settings](../config/dev.exs). If you already have a development server that matches those settings, continue with [Start the application](#start-the-application).

For a new local cluster, choose an unused data directory outside the checkout and make sure the configured port is free. On Linux, you can use the following commands. When prompted, enter the password for the local development role.

```sh
data="$HOME/.local/share/phoexnip/postgres"
mkdir -p "$data"
initdb -D "$data" --username=postgres --encoding=UTF8 --auth=scram-sha-256 --pwprompt
pg_ctl -D "$data" -l "$data/server.log" start
```

Run `initdb` only once. To stop this cluster, run `pg_ctl -D "$data" stop` in the same shell. To start it again, use the same directory and the `pg_ctl` start command.

## Start the application

```sh
bun install --frozen-lockfile
mix setup
mix phx.server
```

Open [localhost:4000](http://localhost:4000). The `setup` alias in [mix.exs](../mix.exs) fetches the Elixir dependencies, prepares `phoexnip_dev`, runs the seed script, and builds the assets. For later starts, run `mix phx.server` with PostgreSQL running.

If setup fails, check the database connection and the first error from Mix. The reset aliases can drop the database and change the Git index. They aren't part of the setup.

## Change tool versions

Update the project settings in `mise.toml` and run `mise install`. Before upgrading PostgreSQL to another major version, back up the databases and verify that you can restore them. Keep the old cluster until you've checked the migrated data with the new server.

## Rename the application

Choose a module name and an application identifier, such as `MyPortal` and `my_portal`. Replace `Phoexnip` and `phoexnip` in the project files, including the Mix project, configuration, assets, and release settings. Rename the corresponding modules and directories under `lib/`. Keep `_web` on the web modules and directories.

Review the changes with `git diff`. Check the database names in `config/dev.exs` and `config/test.exs` before running setup. After setup, run `mix compile` and check that the home page loads.
