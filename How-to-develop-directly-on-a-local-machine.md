#### Set up directly on machine

If Docker doesn't suit your needs, you can follow these instructions to get everything running directly on your machine.

##### Language

You will need to install Erlang, Elixir, and Node.js. You can use a tool like [`asdf`](https://github.com/asdf-vm/asdf) to manage your language dependencies.

Language-level dependencies can be found under `.tool-versions`.

To install Erlang and Elixir on Windows, you can use `choco install elixir`.

##### Database

You will need to install Postgres and set up the `postgres` user with a password. The default connection details are:

```text
username: "postgres"
password: "postgres"
database: "orcasite_dev"
hostname: "localhost"
port: 5432
```

You can pass in custom values using env variables. Full details can be found in [`dev.exs`](config/dev.exs).

Orcasite uses [PostGIS](http://postgis.net/) for location data inside of Postgres. To install on MacOS, run

```shell
brew install postgis
```

To install postgis on Windows, run Stack Builder after installing postgres, and select
PostGIS under Spatial Extensions.