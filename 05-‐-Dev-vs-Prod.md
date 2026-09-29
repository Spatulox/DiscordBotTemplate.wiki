## Overview

One environment variable, `DISCORD_BOT_DEV`, switches the whole template between a
development bot and a production bot. Two bots, two Discord applications, one codebase,
able to sit on the same server without stepping on each other.

<br>

## Accepted values

```bash
DISCORD_BOT_DEV=true     # dev
DISCORD_BOT_DEV=1        # dev
DISCORD_BOT_DEV=false    # production
DISCORD_BOT_DEV=0        # production
DISCORD_BOT_DEV=         # production
# variable absent        # production
```

> Since `@spatulox/simplediscordbot` 4.0.0, `false`, `0`, `no`, `off` and an empty value
> all mean production. Before 4.0.0, **any non-empty value** meant dev, `false` included.

> **Use `true` / `1` for dev, nothing else.** The bot (`BotEnv.dev`) treats every other
> value (`yes`, `dev`...) as dev too, but the `dim` CLI only recognises `true` and `1` :
> with `DISCORD_BOT_DEV=yes` the bot would load `commands_dev/` while `dim` deploys
> `commands/`.

<br>

## What it switches

### 1. Which json files are loaded

`src/utils/HandlersPath.ts` appends `_dev` to the folder name :

```ts
private static get path(): string {
    return BotEnv.dev ? "_dev" : ""
}

// -> ./handler/commands/example.json      in prod
// -> ./handler/commands_dev/example.json  in dev
```

The `_dev` json must declare a **different `name`**, that is what lets both bots be
registered on Discord at the same time :

| File | `name` |
|---|---|
| `handler/commands/example.json` | `example` |
| `handler/commands_dev/example.json` | `example_dev` |

Because `RegisterInteractions` reads the name out of the json rather than hardcoding it,
nothing else in the code has to know which one is running.

### 2. Which Discord ids are used

`src/constantes.ts` returns the DEV set instead of the PROD one :

```ts
export const CHANNELS = BotEnv.dev ? DEV_CHANNELS : PROD_CHANNELS;
export const GUILD_ID = BotEnv.dev ? "your-dev-guild-id" : "your-guild-id";
```

### 3. Where `dim` writes

The CLI follows the same convention : with `DISCORD_BOT_DEV=true` it generates into and
deploys from `commands_dev/` and `context_menu_dev/`.

> This is the point of the whole thing : you can break, redeploy and delete your dev
> interactions freely without ever touching the `id` fields of the production ones.
> Overwriting a production `id` does not update the command, it creates a second one.

<br>

## Running

```bash
npm run dev     # nodemon + ts-node, restarts on every .ts change
npm start       # clear, tsc build, then node dist/
```

> Always run from the **repository root**. `HandlersPath` builds paths like
> `./handler/commands/example.json` and `index.ts` loads `./.env`, both relative to the
> current working directory, not to the source file.

<br>

## A working setup

Two Discord applications, two tokens, one `.env` you swap, or two files and
`dotenv.config({path})` pointed at the right one.

| | dev bot | prod bot |
|---|---|---|
| `DISCORD_BOT_TOKEN` | dev application | prod application |
| `DISCORD_BOT_CLIENTID` | dev application | prod application |
| `DISCORD_BOT_DEV` | `true` | `false` |
| commands read from | `handler/commands_dev/` | `handler/commands/` |
| command names | `example_dev` | `example` |
| channels / guild | `DEV_CHANNELS` | `PROD_CHANNELS` |

Going to production is then : deploy the prod json with `dim` (`DISCORD_BOT_DEV=false`),
commit the ids it writes back, keep the variable at `false`, `npm start`.

<br>

## Logging

`BotConfig.log` in `index.ts` decides, per level, whether a message goes to the console,
to a Discord channel, or both. The template starts with everything on the console only :

```ts
debug: {channelId: CHANNELS.error, console: true, discord: false}
```

Turning `discord: true` on for `error` and `warn` in production gives you an alert channel
for free. Leave `debug` off, it is noisy.

Details in the
[SimpleDiscordBot wiki → Bot Log](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/02-%E2%80%90-Bot-Log).
