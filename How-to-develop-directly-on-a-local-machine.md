# Set up directly on machine

The recommended development option is to use [VS Code with dev containers](https://github.com/orcasound/orcasite/blob/main/README.md#using-vs-code).

If Docker doesn't suit your needs, you can follow these instructions to get everything running directly on your machine.

## Language

You will need to install Erlang, Elixir, and Node.js. You can use a tool like [`asdf`](https://github.com/asdf-vm/asdf) to manage your language dependencies.

Language-level dependencies can be found under `.tool-versions`.

To install Erland and Elixir:

| Platform | Installation Command |
|----------|----------------------|
| MacOS    | `brew install elixir` |
| Windows  | `choco install elixir` |

## Database

You will need to install Postgres and set up the `postgres` user with a password. The default connection details are:

```text
username: "postgres"
password: "postgres"
database: "orcasite_dev"
hostname: "localhost"
port: 5432
```

You can pass in custom values using env variables. Full details can be found in [`dev.exs`](config/dev.exs).

Orcasite uses [PostGIS](http://postgis.net/) for location data inside of Postgres.

To install PostGIS:

| Platform | Installation Steps |
|----------|--------------------|
| **MacOS** | `brew install postgis` |
| **Windows** | Use **Stack Builder** after installing PostgreSQL, then select **PostGIS** under Spatial Extensions |

# Getting everything running

Once you have your environment setup via one of the options above, you can start the project. You'll need to run both the Phoenix server and the Next.js server.

## Server

In a new terminal session, from the root directory:

```shell
> cd server/
> mix deps.get
> mix ecto.setup
> iex -S mix phx.server
```

> **Note**
> For future runs, you can skip running the `mix` commands and just start the server with `iex -S mix phx.server`

The server should soon be available at [`http://localhost:4000`](http://localhost:4000).

## UI

Edit the `ui/package.json` file to change `${UI_PORT:-3000}` to `3000` both times it occurs.

Open another terminal session and run these commands to start Next.js:

```shell
> cd ui/
> npm i
> npm run dev
```

Once everything finishes starting up, you'll be able to access the UI at [`http://localhost:3000`](http://localhost:3000).

Now follow the rest of the instructions starting at [Database Seeding](https://github.com/orcasound/orcasite/blob/main/README.md#database-seeding).