## Overview

An interaction in this template is always two halves : a **json manifest** telling Discord
the command exists, and a **TypeScript function** running when someone uses it.
`dim` owns the first half, `RegisterInteractions.ts` wires the second.

Buttons, modals and select menus have no json at all, they are created at runtime, so
their "name" is simply the `customId` you set on the component.

<br>

## The `dim` CLI

`dim` ([DiscordInteractionManager](https://github.com/spatulox-discord/DiscordInteractionManager))
comes bundled with the template's dependencies. Run it from the repository root :

```bash
npx dim
```

> On WebStorm, use the WebStorm console and type `dim` without `npx`.

```
💠 Discord Interaction Manager CLI
════════════════════════════════════════
1. Manage Interactions      -> deploy / update / delete / list
2. Generate Files           -> create a slash command or a context menu json
3. Help
4. Exit
```

- **Generate Files** walks you through name, description, options, permissions and scope,
  then writes the json into the right folder.
- **Manage Interactions** deploys it to Discord, and writes back the id Discord assigned.
  **Commit that id**, it is what later updates target.
- Listing can also pull commands already registered on Discord back down into json files,
  under `generated_commands/`.

`dim` reads and writes `<DISCORD_INTERACTION_FOLDER>/<category>`, appending `_dev` when
`DISCORD_BOT_DEV=true`, the exact convention `src/utils/HandlersPath.ts` uses to read
them back at runtime.

<br>

## Add a slash command

### Step 1 : generate the json

`npx dim` → **Generate Files** → slash command. It writes `handler/commands/mycommand.json`.

Run it **twice**, once with `DISCORD_BOT_DEV=true` and once with `false`, to get the `_dev`
twin, giving the dev one a different `name`. That is what lets your dev bot and your prod
bot coexist on the same server.

<details>
  <summary>What the generated file looks like</summary>

```json
{
  "name": "example",
  "type": 1,
  "description": "An example slash command",
  "dm_permission": false,
  "integration_types": [0],
  "contexts": [0],
  "command_scope": "global",
  "options": [
    {
      "type": 3,
      "name": "name",
      "description": "The name to greet",
      "required": false
    }
  ]
}
```

</details>

### Step 2 : declare it in the whitelist

`src/utils/HandlersPath.ts` holds a typed list of every json file the bot may load.
`Handlers.load` throws for anything missing from it :

```ts
const HANDLERS_PATHS: Record<HandlerCategory, readonly string[]> = {
    commands: [
        'example',
        'mycommand'      // <- add it here
    ],
    context_menu: [
        'example'
    ]
} as const;
```

The array feeds a TypeScript union, so a typo in step 4 is a compile error rather than a
runtime one.

### Step 3 : write the handler

`src/interactions/commands/mycommand.ts`. The shipped `example.ts` is the shape to copy,
with a rate limit, a try/catch and a reply as an embed :

```ts
import {ChatInputCommandInteraction} from "discord.js";
import {RateLimiter} from "discord.js-rate-limiter";
import {Bot, EmbedManager, Time} from "@spatulox/simplediscordbot";
import {isUserRateLimited} from "../../utils/rateLimiter";

const timeToWait = Time.second.SEC_20.toMilliseconds()
const rateLimiter = new RateLimiter(1, timeToWait)

export async function example(interaction: ChatInputCommandInteraction) {
    if (await isUserRateLimited(interaction, rateLimiter, timeToWait)) {
        return
    }

    try {
        const name = interaction.options.getString("name") ?? interaction.user.username
        await interaction.reply({embeds: [EmbedManager.success(`Hello ${name} !`)]})
    } catch (error) {
        Bot.log.error(`example command failed : ${error}`)
    }
}
```

`EmbedManager` and the other builders are documented in the
[SimpleDiscordBot wiki → Managers](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/04-%E2%80%90-Managers).

### Step 4 : register it

In `src/utils/RegisterInteractions.ts`. Note that the name given to `registerSlash` comes
**from the json**, not from a literal, so the dev and prod names are handled for free :

```ts
private async slash() {
    const json = await Handlers.load('commands', 'mycommand');
    this.manager.registerSlash(json.name, mycommand)
}
```

### Step 5 : deploy

`npx dim` → **Manage Interactions** → deploy. Global commands can take a few minutes to
appear; guild-scoped ones are instant.

<br>

## Buttons, modals, select menus

Same wiring, minus steps 1, 2 and 5, there is nothing to deploy. The name is the
`customId` you gave the component :

```ts
private async button() {
    this.manager.registerButton("my_button_id", myButtonHandler)
}

private async modal() {
    this.manager.registerModal("my_modal_title", myModalHandler)
}

private async select_menu() {
    this.manager.registerSelectMenu("my_select_id", mySelectMenuHandler)
}
```

`InteractionMatchType.START_WITH` lets a single handler serve every `customId` sharing a
prefix, handy for paginated or per-item buttons (`page_1`, `page_2`, …).

> Registering a **method** of a class needs care : passing `instance.method` loses `this`.
> Wrap it : `registerButton("id", (i) => instance.method(i))`. The
> [discord-module wiki → Interactions](https://github.com/spatulox-discord/discord-module/wiki/02-%E2%80%90-Interactions)
> covers this in detail.

<br>

## The json fields, and who owns them

| Field | Who fills it |
|---|---|
| `name`, `description`, `options`, `contexts`… | you, through the generator |
| `command_scope` | you, at generation time : `"global"` or `"guild"` |
| `default_member_permissions_string` | you : an array of discord.js `PermissionFlagsBits` keys, e.g. `["ModerateMembers"]`, empty for everyone |
| `default_member_permissions` | `dim`, computed from the field above |
| `id` | `dim`, after the first deploy : a string when global, a `{guildId: id}` map when guild-scoped |

> **Changing the scope of an existing interaction** needs **both** `command_scope` **and**
> `id` edited to the matching shape. A plain update will not do it.

<br>

## Not supported

- **Components** are not registered on Discord, so `dim` does not manage them. That is
  why buttons, modals and select menus skip the json entirely.
- **Activities** are a separate Discord product and are out of scope.
