# bloodycord

A Discord library for [Blood](https://github.com/anomalyco/blood).

| Folder | What it is |
|---|---|
| [`src/`](src) | `bloodycord`: REST, gateway, slash commands, components and events |
| [`rpc/`](rpc) | `bloodycord.rpc`: Rich Presence and the rest of the Discord app's local RPC. It needs no token and doesn't use `bloodycord` |
| [`examples/`](examples) | `pingbot`, a bot, and `presence`, a Rich Presence card |

Made with Blood 0.0.19.

## A bot

```blood
namespace mybot

@derive(bloodycord.Commands)
service Greetings {
    /// Says hello to someone
    @bloodycord.options(who: "Who to greet")
    fn hello(mut ctx: bloodycord.Context, who: bloodycord.User) fails { bloodycord.Error }
}

layer Greetings.Live: Greetings needs { bloodycord.Rest } {
    fn hello(mut ctx: bloodycord.Context, who: bloodycord.User) fails { bloodycord.Error } {
        ctx.reply("Hello, ${who.display_name()}!")?
    }
}

pub fn main() -> u8 {
    provide { bloodycord.Host, bloodycord.Events.None, Greetings.Live, Greetings.Set } {
        bloodycord.run(bloodycord.BotConfig {}) catch { e => {
            std.sys.Stdio.eprintln("The bot stopped: $e")
            return 1
        } }
        0
    }
}
```

The function's name, doc comment and parameters become the slash command, and it is registered when the bot starts. An `Option<T>` parameter is an optional one.

To hear about messages, members and so on, replace `bloodycord.Events.None` with a layer of your own for `bloodycord.Events`. It only has to define the events it wants. [`examples/pingbot`](examples/pingbot/main.blood) does that, and also shows buttons, cooldowns, permissions and command groups:

```sh
DISCORD_TOKEN=... blood run pingbot.main
```

`pingbot` asks for the message content intent, which has to be turned on in the Developer Portal. Set `dev_guild` in `BotConfig` to register commands in one server only while you try them out.

REST calls are grouped as in Discord's documentation: `bloodycord.channels`, `guilds`, `users`, `webhooks`, `applications` and `invites`. For a route that has no function yet, use `bloodycord.api.fetch`.

## Rich Presence

```blood
namespace mycard

pub fn main() -> u8 {
    provide { std.sys.Host, bloodycord.rpc.Host } {
        try { show()?; 0 } catch { e => { std.sys.Stdio.eprintln(std.text.show(e)); 1 } }
    }
}

fn show() needs { bloodycord.rpc.Pipe, std.sys.Clock, std.sys.Env } fails { bloodycord.rpc.Error } {
    let discord = bloodycord.rpc.connect("YOUR_APPLICATION_ID")?
    defer discord.close()
    discord.set_activity(bloodycord.rpc.Activity.new().with_details("Writing Blood").with_start_now())?
    // The card stays for as long as the connection is open.
    while true { let _ = discord.next_event(std.time.seconds(60))? }
}
```

Or run the example, with Discord open: `blood run presence.main -- YOUR_APPLICATION_ID`

## Using it in another project

Blood only takes a `.Path` dependency from the same workspace, so other projects need this repository's Git URL:

```blood
Package {
    name: "mybot"
    entry: "mybot.main"
    deps: [
        Dep { name: "bloodycord", source: .Git { url: "...", branch: "main" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

For Rich Presence, this is the only dependency needed:

```blood
Dep { name: "bloodycord.rpc", source: .Git { url: "...", branch: "main", path: "rpc" }, allow_ffi: true, caps: [.Clock, .Env, .Net] }
```

Run `blood pkg lock` after changing either.

## What's missing

- Voice audio, gateway compression, and a cache of every member.
- Functions for the less common REST routes.
- `ctx.await_press` holds one of the bot's workers while it waits (`workers` in `BotConfig`, 8 by default).
- Blood's TLS has not been audited, and Blood itself is still pre-alpha.

## Tests

```sh
blood test && blood check && blood lint
```
