# Writing run configurations

A run configuration says how to start a Spring Boot app: which Spring profiles, which environment
variables and which arguments. It works like IntelliJ's Run/Debug Configurations.

Configurations live in `.vscode/spring-run.json` in the project folder. Open it from the pencil button in
the Spring Boot panel's title bar, or from the gear button in the status bar, then **Edit configurations…**. The file is created when it is missing.

## Quick start

1. Open the file: pencil button in the Spring Boot panel, or gear button, then **Edit configurations…**.
2. Put the cursor between the `[` and `]` of `"configurations"` and press **Ctrl+Space**.
3. Pick one of the ready-made entries, for example **New configuration: profiles + env file**.
4. Fill in the highlighted fields and press **Tab** to move to the next one.
5. Save. The new configuration shows up in the gear menu right away.

Hover any field name in the file to see what it does. Wrong field names and wrong types are underlined.

## A full example

```json
{
  "configurations": [
    {
      "name": "local",
      "profiles": "local",
      "envFile": "~/.my-app-local.env"
    },
    {
      "name": "local on port 8081",
      "profiles": ["local", "dev"],
      "env": { "SERVER_PORT": "8081", "FEATURE_X_ENABLED": true },
      "programArgs": "--logging.level.root=DEBUG"
    },
    {
      "name": "orders only",
      "app": "orders-service",
      "profiles": "local,orders",
      "extraArgs": "--offline"
    }
  ]
}
```

## Fields

| Field | Required | What it does | Example |
| --- | --- | --- | --- |
| `name` | yes | Name in the gear menu and on the status bar. | `"local"` |
| `app` | no | Offer this configuration for one app only: its folder name or its name in the app picker. Leave it out to offer it for every app. | `"orders-service"` |
| `profiles` | no | Spring profiles to activate. Sets `SPRING_PROFILES_ACTIVE`. | `"local,dev"` or `["local", "dev"]` |
| `envFile` | no | File of `KEY=VALUE` lines loaded as environment variables. `export`, quotes and `#` comments are allowed. Relative to the app folder; `~` is your home folder. | `"~/.my-app-local.env"` |
| `env` | no | Environment variables typed in place. They win over `envFile`. | `{ "SERVER_PORT": "8081" }` |
| `programArgs` | no | Arguments for the app's `main` method (IntelliJ's Program arguments). | `"--server.port=8081"` |
| `extraArgs` | no | Extra arguments for Gradle or Maven itself. | `"--offline"` |

## Choosing a configuration

- With one configuration, Run and Debug use it.
- With several, the first Run asks which one. The choice is remembered per app.
- Switch at any time: expand the app in the Spring Boot panel and click a configuration, or use the gear
  button. The selected one has a check mark.
- Without any configuration, the app runs as `Default`, with no extra settings.

## Good to know

- The file must be plain JSON: no comments and no trailing commas. If it is broken, you get one warning
  and the file is ignored until you fix it.
- Keep secrets out of this file, because it is usually committed. Put them in an `envFile` outside the
  repository, for example in your home folder. Values from `envFile` and `env` are never printed; the
  terminal lists only the variable names.
- Each project folder of a multi-root workspace has its own `.vscode/spring-run.json`.
- The older `springButtons.configurations` setting still works. Its entries come after the ones in the
  file.
