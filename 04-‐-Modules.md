## Overview

A **module** groups one feature and the Discord events it listens to. The `ModuleManager`
binds the handlers declared by a module when it is enabled, and unbinds them when it is
disabled. All of it live, without restarting the bot.

Anything that reacts to a Discord *event* belongs in a module. Anything that reacts to a
*command* belongs in `src/interactions/`, see
[03 - Interactions](https://github.com/Spatulox/DiscordBotTemplate/wiki/03-%E2%80%90-Interactions).

<br>

## Writing a module

Extend `Module`, give it a `name` and a `description` (both shown in the UI panel), and
declare an `events` getter. That is the whole contract. Here is `ExampleModule`,
shipped with the template :

```ts
import {Module, ModuleEventsMap} from "@spatulox/discord-module";
import {Bot} from "@spatulox/simplediscordbot";
import {Events, Message} from "discord.js";

export class ExampleModule extends Module {

    name: string = "Example Module"
    description: string = "Logs every message sent by a human"

    get events(): ModuleEventsMap {
        return {
            [Events.MessageCreate]: (message: Message) => this.onMessage(message)
        }
    }

    private onMessage(message: Message) {
        if (message.author.bot) return
        Bot.log.debug(`${message.author.username} : ${message.content}`)
    }
}
```

> Only the events you declare are bound, nothing else is attached to the client.
> An event can also map to an **array** of handlers.
>
> The arrow function is what keeps `this` pointing at the module. Handing over
> `this.onMessage` directly would lose it.

<br>

## Registering it

In `src/utils/RegisterModules.ts` :

```ts
private async init() {
    this.manager.register(new ExampleModule())

    if (Bot.client && Bot.client.user) {
        this.manager.enableAll()
    }
}
```

`ModuleManager` is a singleton : `createOrGetInstance(Bot.client)` gives you the one
instance for the process. **A module is disabled by default**, hence the `enableAll()`.

<br>

## The ModuleUI panel

`index.ts` posts a control panel into the `module_ui` channel from `src/constantes.ts` :

```ts
new ModuleUI(client, CHANNELS.module_ui)
```

One entry per registered module, with a toggle. Flipping it stops the module's handlers
from firing immediately, no restart, no redeploy.

> Put that channel somewhere only your staff can see. Anyone able to press the buttons can
> turn any feature of the bot off.
>
> Deployment advice lives in the
> [discord-module wiki → ModuleUI](https://github.com/spatulox-discord/discord-module/wiki/03-%E2%80%90-ModuleUI).

<br>

## Modules that need to remember something

`@spatulox/discord-module` ships specialised base classes. Extend these instead of
`Module` when plain event handling is not enough :

| Class | For |
|---|---|
| `ModuleWithCache<T>` | per-instance state persisted to disk |
| `ModuleWithStaticCache` | state shared by every instance of the module |
| `ModuleWithCachedMessage` | a message the module owns and keeps updating |
| `MultiModule` | a group of modules presented as one entry in the UI |

They are fully documented in the
[discord-module wiki → Modules](https://github.com/spatulox-discord/discord-module/wiki/01-%E2%80%90-Modules).
This wiki does not repeat it.

Persistence goes through `CacheManager`, which writes a `.utilscache/` folder. The
`CACHE_FOLDER` env variable sets where that folder is created, relative to the working
directory, useful when several bots run from the same repository, see
[06 - Multi Bot](https://github.com/Spatulox/DiscordBotTemplate/wiki/06-%E2%80%90-Multi-Bot).

<br>

## Reaching a module from a command

A slash command handler can ask the `ModuleRegistry` for a live module instance rather
than building its own. This is why `index.ts` calls `RegisterModules.create()` **before**
`RegisterInteraction.create()` : the instances have to exist first.

The registry API is described in the
[discord-module wiki → Modules → Module Registry](https://github.com/spatulox-discord/discord-module/wiki/01-%E2%80%90-Modules).
