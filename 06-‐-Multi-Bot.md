## Overview

The `feat/multi-bot` branch is the same template arranged for **several bots living in one
repository**. Each bot is an independent folder under `src/`, with its own token, its own
`Client` and its own entry point; `src/share/` holds everything two bots would otherwise
duplicate.

```bash
git checkout feat/multi-bot
```

> **One bot = one process.** `Bot`, `ModuleManager` and `InteractionsManager` are
> process-wide singletons, so two bots cannot share a single Node process. The bots are
> started as separate processes by [`concurrently`](https://www.npmjs.com/package/concurrently).

<br>

## Layout

```
src/
  share/                     everything used by more than one bot
    BotType.ts               enum : one entry per bot, value = folder name
    HandlersPath.ts          loads handler json for a given bot, dev/prod aware
    modules/                 shared modules      (LogMessages)
    interactions/            shared interactions (ping)
    managers/                shared helpers around discord.js entities
    utils/                   shared utilities    (rateLimiter)
  bot_one/
    .env.bot_one             this bot's token (gitignored)
    handler/                 interaction manifests, deployed by `dim`
      commands/ commands_dev/ context_menu/ context_menu_dev/
    src/
      index.ts               entry point : builds the Bot and registers everything
      client.ts              this bot's Client and intents
      constantes.ts          this bot's channel / guild ids
      activities.ts          activities randomly displayed
      interactions/          this bot's own interactions
      modules/               this bot's own modules
      utils/
        RegisterInteractions.ts  maps interaction names -> functions
        RegisterModules.ts       registers and enables the modules
  bot_two/                   same structure
```

<br>

## Setup and run

```bash
npm install
cp src/bot_one/.env.bot_one.example src/bot_one/.env.bot_one
cp src/bot_two/.env.bot_two.example src/bot_two/.env.bot_two
```

**One Discord application per bot**. Fill `DISCORD_BOT_TOKEN` and `DISCORD_BOT_CLIENTID`
in each file, then the ids in each `src/<bot>/src/constantes.ts`.

```bash
npm run dev       # both bots, nodemon + ts-node, restart on every .ts change
npm run bot_one   # one bot alone
npm run bot_two
npm start         # build then run both from dist/
```

Each `.env` also points at that bot's own folders, so nothing collides :

```
DISCORD_INTERACTION_FOLDER=./src/bot_one/handler
CACHE_FOLDER=./src/bot_one
```

> `CACHE_FOLDER` matters : without it, the `.utilscache/` written by `CacheManager` would
> be shared by every bot in the repository.

<br>

## `BotType` : how a bot names itself

```ts
export enum BotType {
    BOT_ONE = "bot_one",
    BOT_TWO = "bot_two",
}
```

**The value must match the folder name**, it is what builds the path to the handler json.
`HandlersPath` takes it as its first argument :

```ts
const path = `./src/${bot}/handler/${category}${this.path}/${handler}.json`;
```

so a load looks like :

```ts
const json = await Handlers.load(RegisterInteraction.BOT, 'commands', 'example');
```

Each bot's register classes hold their own constant :

```ts
export class RegisterInteraction {
    private static readonly BOT = BotType.BOT_ONE
    ...
}
```

Note that `HANDLERS_PATHS` in `src/share/HandlersPath.ts` is a **single whitelist for every
bot combined** : a json name only has to appear once, whichever bot owns it.

<br>

## The one rule about `src/share/`

**`share/` must never import from a bot folder.** The dependency flows one way :
`bot_one -> share`, `bot_two -> share`.

Importing `bot_one/` from `share/` creates a cycle between the library and the apps, and
drags bot-specific code into every bot that touches `share`.

When shared code needs to know which bot is running it, **pass a `BotType` in**. That is
what `LogMessages` does :

```ts
// src/share/modules/LogMessages.ts
export class LogMessages extends Module {
    private readonly bot: BotType

    constructor(bot: BotType) {
        super()
        this.bot = bot
    }

    private onMessage(message: Message) {
        if (message.author.bot) return
        Bot.log.debug(`[${this.bot}] ${message.author.username} : ${message.content}`)
    }
}
```

```ts
// src/bot_one/src/utils/RegisterModules.ts
this.manager.register(new LogMessages(RegisterModules.BOT))
```

<br>

## What the example bots show

- **`/example`** on bot one and **`/example_two`** on bot two : a command belonging to a
  single bot, living in `src/<bot>/src/interactions/commands/`.
- **`/ping`** on **both** : one implementation in
  `src/share/interactions/commands/ping.ts`, registered twice, each bot loading its own
  `handler/commands/shared_example.json`. The two json files declare the same `name`, so
  the command looks identical on Discord while each bot deploys and owns its own copy.
- **`LogMessages`** : one shared module registered by both bots, told which bot it belongs
  to.
- **`ExampleModule`** : a module only one bot needs.

The shared `ping` also shows how to keep a shared handler bot-aware without a `BotType` :
it reads `Bot.botName`, the name of the Discord account, which is per-process.

```ts
await interaction.reply({
    embeds: [EmbedManager.success(`Pong ! \`${latency}ms\` — from **${Bot.botName}**`)]
})
```

<br>

## Deploying the interactions

`dim` is a **separate process** and calls `dotenv.config()` with no argument, so it only
ever reads a `.env` at the repository root, never `src/<bot>/.env.<bot>`. Run it **once
per bot**, giving it that bot's variables :

```bash
# from the repository root, once per bot
env $(grep -vE '^\s*(#|$)' src/bot_one/.env.bot_one | xargs) npx dim
```

`DISCORD_INTERACTION_FOLDER` is already in that file and points at
`./src/bot_one/handler`. Its own default is `./handlers`, which no bot uses here, so it
always has to be provided.

<details>
  <summary>Simpler alternative</summary>

  Drop a temporary root `.env` holding the variables of the bot you are working on, run
  `npx dim`, then delete it. Same result, easier to type.

</details>

The rest (generating the json, the field-ownership table, changing an interaction's
scope) is identical to the single-bot branch, see
[03 - Interactions](https://github.com/Spatulox/DiscordBotTemplate/wiki/03-%E2%80%90-Interactions).

<br>

## Add a third bot

1. Copy `src/bot_one/` to `src/bot_three/`.
2. Add `BOT_THREE = "bot_three"` to `src/share/BotType.ts`, the value must match the
   folder name.
3. In the new folder, update `dotenv.config({path})` in `index.ts`, the `BOT`
   constant in both `Register*.ts`, and the `name` of every `handler/**/*.json` so it does
   not clash with another bot on the same server.
4. Create `src/bot_three/.env.bot_three` with its own token,
   `DISCORD_INTERACTION_FOLDER=./src/bot_three/handler` and `CACHE_FOLDER=./src/bot_three`.
5. Add the scripts to `package.json` :
   ```json
   "dev": "concurrently \"npm run bot_one\" \"npm run bot_two\" \"npm run bot_three\"",
   "bot_three": "nodemon -e ts --exec ts-node src/bot_three/src/index.ts"
   ```
   and add it to `startjs` too.
