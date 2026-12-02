## Overview

The template is thin on purpose : almost everything it uses comes from four other
repositories. This page is the reference desk : *"where does this class live, and which
wiki do I open ?"*

```
                    DiscordBotTemplate
                     |            |
   @spatulox/simplediscordbot   @spatulox/discord-module
                     |            |
                     +-----+------+
                           |
                    @spatulox/utils

              dim  (DiscordInteractionManager CLI, run by hand)
```

<br>

## Where does X live ?

| You are looking for | Import from | Documented in |
|---|---|---|
| `Bot`, `BotConfig`, `RandomBotActivity`, `BotEnv` | `@spatulox/simplediscordbot` | [SimpleDiscordBot wiki](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/01-%E2%80%90-Starting) |
| `EmbedManager`, `ComponentManager`, `ButtonManager`, `ModalManager`, `SelectMenuManager`, `WebhookManager`, `ReactionManager` | `@spatulox/simplediscordbot` | [SimpleDiscordBot wiki → Managers](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/04-%E2%80%90-Managers) |
| `GuildManager`, `UserManager` | `@spatulox/simplediscordbot` | [SimpleDiscordBot wiki → Managers](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/04-%E2%80%90-Managers) |
| `DiscordRegex`, `SimpleColor`, `SimpleDiscordBotInfo` | `@spatulox/simplediscordbot` | [SimpleDiscordBot wiki → Other Tools](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/05-%E2%80%90-Other-Tools) |
| `Module`, `ModuleWithCache`, `ModuleWithStaticCache`, `ModuleWithCachedMessage`, `MultiModule`, `ModuleManager`, `ModuleRegistry` | `@spatulox/discord-module` | [discord-module wiki → Modules](https://github.com/spatulox-discord/discord-module/wiki/01-%E2%80%90-Modules) |
| `InteractionsManager`, `InteractionType`, `InteractionMatchType` | `@spatulox/discord-module` | [discord-module wiki → Interactions](https://github.com/spatulox-discord/discord-module/wiki/02-%E2%80%90-Interactions) |
| `ModuleUI` | `@spatulox/discord-module` | [discord-module wiki → ModuleUI](https://github.com/spatulox-discord/discord-module/wiki/03-%E2%80%90-ModuleUI) |
| `Time`, `Log`, `SimpleMutex`, `FileManager`, `CacheManager` | `@spatulox/simplediscordbot` *(re-exported)* or `@spatulox/utils` | [utils wiki](https://github.com/spatulox-discord/utils/wiki) |
| the `dim` CLI | *(binary, not an import)* | [DiscordInteractionManager README](https://github.com/spatulox-discord/DiscordInteractionManager#readme) |

> `Time`, `Log`, `SimpleMutex`, `FileManager` and `CacheManager` actually live in
> `@spatulox/utils` and are **re-exported** by `@spatulox/simplediscordbot` for backward
> compatibility. Importing them from either package works and gives the same class.
> The template imports them from `simplediscordbot` so there is one dependency less to
> declare.

<br>

## The repositories

### [SimpleDiscordBot](https://github.com/spatulox-discord/SimpleDiscordBot) : `@spatulox/simplediscordbot`

The framework layer over discord.js. `new Bot(client, config)` performs the login and
installs the logging system; the *managers* are where its value is : builders for embeds,
components, buttons, modals, select menus, and wrappers around guilds, channels, roles,
invites and users.

The template uses `Bot`, `BotConfig`, `BotEnv`, `EmbedManager`, `Time` and `FileManager`.

📖 [Wiki](https://github.com/spatulox-discord/SimpleDiscordBot/wiki), 5 pages :
Starting, Bot Log, Message & Interaction wrapper, Managers, Other Tools.

### [discord-module](https://github.com/spatulox-discord/discord-module) : `@spatulox/discord-module`

The module system and the interaction router. A module declares the Discord events it
listens to and can be toggled live; `InteractionsManager` maps interaction names to
functions so there is no giant `switch` on `interaction.commandName`.

The template uses `Module`, `ModuleManager`, `ModuleUI` and `InteractionsManager`.

📖 [Wiki](https://github.com/spatulox-discord/discord-module/wiki), 3 pages :
Modules, Interactions, ModuleUI.

### [DiscordInteractionManager](https://github.com/spatulox-discord/DiscordInteractionManager) : `dim`

The interactive CLI that generates the interaction json files and deploys, updates,
deletes and lists them on Discord. It is a **development tool**, not a runtime dependency.
You run it by hand when a command changes.

📖 [README](https://github.com/spatulox-discord/DiscordInteractionManager#readme), no wiki yet ;
the README is complete.
See also [03 - Interactions](https://github.com/Spatulox/DiscordBotTemplate/wiki/03-%E2%80%90-Interactions)
for how the template wires it in.

### [utils](https://github.com/spatulox-discord/utils) : `@spatulox/utils`

Discord-agnostic Node utilities shared by the two packages above : `Time` (readable
durations), `Log`, `SimpleMutex`, `FileManager` and `CacheManager` (the `.utilscache/`
folder, relocatable with `CACHE_FOLDER`), plus `InternetChecker`.

📖 [Wiki](https://github.com/spatulox-discord/utils/wiki), 5 pages :
FileManager, CacheManager, Time, Log, SimpleMutex.

<br>

## Versions the template pins

From `package.json` on `main` :

| Dependency | Range |
|---|---|
| `@spatulox/simplediscordbot` | `^5.2.0` |
| `@spatulox/discord-module` | `^0.12.0` |
| `discord.js` | `^14.28.1` |
| `@discordjs/builders` | `^1.15.0` |
| `discord.js-rate-limiter` | `^1.3.2` |
| `dotenv` | `^18.0.9` |
| `node-schedule` | `^2.1.2` |

`@spatulox/utils` is not listed : it is a direct dependency of
`@spatulox/simplediscordbot` and a peer dependency of `@spatulox/discord-module`, so npm
installs a single flat copy on its own when both accept the same version. With
simplediscordbot 5.2.0 (`^0.4.0`), that takes discord-module 0.12.0 or later : 0.11.x asks
for `^0.2.0` and gets its own copy. Add it to `package.json` only if you want to
import from it directly rather than through the re-exports.

`discord.js` is a **peer dependency** of both packages, so the version resolved here is
the one everybody uses, no duplicated discord.js in `node_modules`.

`dim` needs no entry either : `@spatulox/discord-interaction-manager` ships as a
dependency of `@spatulox/simplediscordbot`, which is why `npx dim` works right after
`npm install`.

Dependabot and a weekly `npm audit fix` workflow keep these ranges moving on their own,
see `.github/dependabot.yml` and `.github/workflows/audit-fix.yml`.

***

Feel free to ask any question on the [Discord](https://discord.gg/bAAZebKKYS)
