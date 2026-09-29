## Overview

From an empty Discord application to a bot answering `/example`, in five steps.
The framework handles the login and the logging, so there is no boilerplate to write,
only values to fill in.

> Everything on this page describes the `main` branch (one bot).
> For several bots in one repository, see [06 - Multi Bot](https://github.com/Spatulox/DiscordBotTemplate/wiki/06-%E2%80%90-Multi-Bot).

<br>

## Step 0 : Create your bot on the Discord Dev Portal

Resources :

- [Discord Dev Portal](https://discord.com/developers/applications)
- [Youtube video about the dev portal](https://youtu.be/zrNloK9b1ro)

Keep two things from that page : the **bot token** and the **application (client) id**.
Invite the bot to a server you own : you will need channel ids from it in step 3.

<br>

## Step 1 : Get the template

Click **Use this template** on [the repository](https://github.com/Spatulox/DiscordBotTemplate),
or clone it :

```bash
git clone https://github.com/Spatulox/DiscordBotTemplate.git my-bot
cd my-bot
npm install
```

<br>

## Step 2 : Setup the ENV variables

```bash
cp .env.example .env
```

| Variable | What it is |
|---|---|
| `DISCORD_BOT_TOKEN` | your bot token, from the dev portal |
| `DISCORD_BOT_CLIENTID` | the application id, used by the `dim` CLI to deploy interactions |
| `DISCORD_BOT_DEV` | `true` (or `1`) = dev mode, anything else (`false`, empty...) = production |
| `DISCORD_INTERACTION_FOLDER` | folder scanned by `dim`. The template sets it to `./handler` |
| `CACHE_FOLDER` | prefix where `CacheManager` creates its `.utilscache/` folder |

> Only `true` / `1` mean dev, for the bot and for `dim` alike. With simplediscordbot 3.x,
> `false` still counted as dev.
> See [05 - Dev vs Prod](https://github.com/Spatulox/DiscordBotTemplate/wiki/05-%E2%80%90-Dev-vs-Prod).

> `dim` defaults to a folder named `handlers`, this template uses the singular `handler`.
> That is exactly why `DISCORD_INTERACTION_FOLDER` is set in `.env`. Change one, change
> the other.

<br>

## Step 3 : Fill in your Discord ids

Open `src/constantes.ts` and replace the placeholders. There are two sets, and
`DISCORD_BOT_DEV` decides which one is used :

```ts
const DEV_CHANNELS = {
    log: "your-dev-log-channel-id",
    error: "your-dev-error-channel-id",
    module_ui: "your-dev-module-panel-channel-id"
} as const;

const PROD_CHANNELS = {
    log: "your-log-channel-id",
    error: "your-error-channel-id",
    module_ui: "your-module-panel-channel-id"
} as const;

export const CHANNELS = BotEnv.dev ? DEV_CHANNELS : PROD_CHANNELS;

export const GUILD_ID = BotEnv.dev ? "your-dev-guild-id" : "your-guild-id";
```

`module_ui` is the channel where the module control panel will be posted, see
[04 - Modules](https://github.com/Spatulox/DiscordBotTemplate/wiki/04-%E2%80%90-Modules).

<details>
  <summary>Where do I find a channel id ?</summary>

  Enable *Developer Mode* in Discord (User Settings → Advanced), then right-click a
  channel → **Copy Channel ID**. Same for the server itself → **Copy Server ID** for
  `GUILD_ID`.

</details>

<br>

## Step 4 : Run it

```bash
npm run dev     # nodemon + ts-node, restarts on every .ts change
npm start       # build then run dist/
```

> Always run from the **repository root**. `.env` and `handler/` are resolved from the
> current working directory, not from the file that reads them.

<br>

## What you get out of the box

- **`/example`** : a slash command with one optional `name` option, rate limited to once
  every 20 seconds per user, replying with an embed.
  Its json lives in `handler/commands/example.json`, its code in
  `src/interactions/commands/example.ts`.
- **`ExampleModule`** : a module logging every human message, that can be turned off
  without restarting the bot.
- **The ModuleUI panel** : posted in the `module_ui` channel, one button per module.

The slash command still has to be **deployed to Discord** before it shows up in the
client. That is the `dim` CLI, and the subject of
[03 - Interactions](https://github.com/Spatulox/DiscordBotTemplate/wiki/03-%E2%80%90-Interactions).
