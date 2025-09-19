# Using docker-compose directly

The recommended development option is to use [VS Code with dev containers](https://github.com/orcasound/orcasite/blob/main/README.md#using-vs-code).

If you prefer not to use VS Code dev containers, the easiest way to develop in docker is by starting up docker-compose manually (using the dev compose file):

```shell
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

> **Note**
> You can also set the `COMPOSE_FILE` environment variable to avoid having to specify the compose files every time. This one-liner will do that for you no matter which subdirectory you're in:
>
> ```shell
> export COMPOSE_FILE=`git rev-parse --show-toplevel`/docker-compose.yml:`git rev-parse --show-toplevel`/docker-compose.dev.yml
> ```
>
> After setting COMPOSE_FILE, you can just run `docker-compose up -d` from anywhere in the project.

Once you have the services started, you can start a session inside the `web` container:

```shell
docker-compose exec web bash
```

From here you can follow the instructions at [Getting Everything Running](https://github.com/orcasound/orcasite/blob/main/README.md#getting-everything-running) to get everything started.

> **Note**
> The `docker-compose` setup uses bind mounting for the source files, which means if you edit the source on your host file system, the changes will get picked up and live reloaded in your browser.