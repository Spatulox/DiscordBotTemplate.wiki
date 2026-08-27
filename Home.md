# Welcome to the DiscordBotTemplate wiki !

**DiscordBotTemplate** is a ready-to-use [discord.js](https://discord.js.org) bot starter
written in TypeScript. Login, logging, module toggling, interaction routing and command
deployment are already wired — the repository only contains what is specific to *your*
bot.

Some parts of the wiki have been AI Generated based on the code and manually reviewed and updated

<br>

## The stack

The template is the top of a small ecosystem. It imports two packages, which themselves
share a common utility package, and it drives one CLI :

```
                    DiscordBotTemplate            <-- you are here
                     |            |
   @spatulox/simplediscordbot   @spatulox/discord-module
                     |            |
                     +-----+------+
                           |
                    @spatulox/utils

              dim  (DiscordInteractionManager CLI, run by hand)
```

Everything the template does is explained here **as the template uses it**, then hands off
to the wiki of the repository that owns the concept.

| Repository | Owns | Documentation |
|---|---|---|
| **DiscordBotTemplate** | the starter itself, `handler/` conventions, register classes | this wiki |
| [SimpleDiscordBot](https://github.com/spatulox-discord/SimpleDiscordBot) | `Bot`, `BotEnv`, `EmbedManager`, `GuildManager`, `DiscordRegex`, `SimpleColor` | [wiki](https://github.com/spatulox-discord/SimpleDiscordBot/wiki) |
| [discord-module](https://github.com/spatulox-discord/discord-module) | `Module`, `ModuleManager`, `ModuleUI`, `InteractionsManager` | [wiki](https://github.com/spatulox-discord/discord-module/wiki) |
| [DiscordInteractionManager](https://github.com/spatulox-discord/DiscordInteractionManager) | the `dim` CLI that generates and deploys the interaction json | [README](https://github.com/spatulox-discord/DiscordInteractionManager#readme) |
| [utils](https://github.com/spatulox-discord/utils) | `Time`, `Log`, `FileManager`, `CacheManager`, `SimpleMutex` | [wiki](https://github.com/spatulox-discord/utils/wiki) |

<br>

## This wiki provides

- [01 - Getting Started](https://github.com/Spatulox/DiscordBotTemplate/wiki/01-%E2%80%90-Getting-Started) — from an empty Discord application to a bot online
- [02 - Project Layout](https://github.com/Spatulox/DiscordBotTemplate/wiki/02-%E2%80%90-Project-Layout) — what every file is for, and which ones you edit
- [03 - Interactions](https://github.com/Spatulox/DiscordBotTemplate/wiki/03-%E2%80%90-Interactions) — adding a slash command, a button, a modal
- [04 - Modules](https://github.com/Spatulox/DiscordBotTemplate/wiki/04-%E2%80%90-Modules) — toggleable features and the ModuleUI panel
- [05 - Dev vs Prod](https://github.com/Spatulox/DiscordBotTemplate/wiki/05-%E2%80%90-Dev-vs-Prod) — running a dev bot and a prod bot side by side
- [06 - Multi Bot](https://github.com/Spatulox/DiscordBotTemplate/wiki/06-%E2%80%90-Multi-Bot) — several bots in one repository (`feat/multi-bot`)
- [07 - The Ecosystem](https://github.com/Spatulox/DiscordBotTemplate/wiki/07-%E2%80%90-The-Ecosystem) — where each class lives, and which wiki to open

<br>

## Two branches

| Branch | What it is |
|---|---|
| `main` | **one bot** — the default, and what most of this wiki describes |
| `feat/multi-bot` | **several bots** in one repository, with a shared `src/share/` folder |

***

Feel free to ask any question on the [Discord](https://discord.gg/bAAZebKKYS)
