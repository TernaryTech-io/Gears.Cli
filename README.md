# Gears.Cli

The `gears` command: work on a [Gears](https://github.com/TernaryTech-io/Gears.Core) project's code on your
own machine, and send your changes back to its server. Gears is a self-hosted low-code builder for
data-driven applications.

> Gears.Cli is early and actively evolving, so commands may change. It needs the .NET 10 SDK and git.

## Install

```
dotnet tool install -g Gears.Cli
```

Update it with `dotnet tool update -g Gears.Cli`.

## Use

```
gears login --server http://localhost:5180      # signs in in the browser; --device for a code, --paste for a token
gears projects
gears clone online-shop                         # your role on the project must be Developer or Owner
cd online-shop
# edit Models/Generated/*.g.cs (declarations) or Models/*.cs (behavior), then commit
gears build                                     # local build, and what a push would change
gears push                                      # --confirm for risky changes, --rename Product.Name=Title
gears pull                                      # the Studio's and others' changes
```

| Command | What it does |
|---|---|
| `gears login`, `gears logout` | Sign in to a server, or forget its token. |
| `gears projects` | List the projects you can see. |
| `gears clone`, `gears pull`, `gears push` | Get a project's repository, and trade commits with the server. |
| `gears build` | Build the project and run its node tests, then check what a push would change in the model. |
| `gears status` | Compare the clone with the server. |
| `gears nodes new`, `gears nodes list` | Create a project of node types, or list the ones an environment has. |
| `gears connectors new`, `gears connectors list` | Create a connector to an outside system, or list the ones an environment can use. |
| `gears db migrate`, `gears db update` | Migrate your own database, or the server's Development database. |

`gears <command> --help` lists a command's options.

## Your sign-in

Tokens are kept as plain text in `~/.gears/credentials.json` (or in the folder `GEARS_CONFIG_DIR` names). If one
leaks, revoke it from the Studio's Account page.

## License

[Mozilla Public License 2.0](LICENSE). Copyright 2026-present Ternary Technology, LLC.
