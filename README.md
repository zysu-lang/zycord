# zycord

A framework for Discord bots in [zysu](https://github.com/zysu-lang/zysu). A function is a command: its name, comment and
parameters are what people see, and what it returns is the answer.

It is experimental: a personal project, made for fun and entirely vibecoded. AI models wrote the code, and one person
directed the work.

> **zycord is not ready for production.** It changes between versions, and it has not had a security audit.

```elixir
from zycord import { Bot, BotConfig, Member }

mod Hello do
  # Says hello.
  @Bot.command
  pub fn hello(
    # To whom.
    @Bot.option who: Member?
  ) :: String do
    if (who == nil), do: "Hello!", else: "Hello, #{Member.name(who)}!"
  end
end

@Bot.app(commands: [Hello])
mod Main do
  pub fn main(_args: [String]) :: :ok, do: Bot.run(Main, BotConfig.from_env())
end
```

This registers `/hello` with Discord and answers it.

## Run it

You need [zysu](https://github.com/zysu-lang/zysu) 0.5.5 or newer, and the token of a bot from the
[Discord developer portal](https://discord.com/developers/applications).

```sh
mkdir -p hello/src && cd hello
printf '[project]\nname = "hello"\n' > zysu.toml
zysu add zycord
```

Save the program above as `src/main.sz`. Then:

```sh
export DISCORD_TOKEN=...    # in the portal, under Bot
export DISCORD_GUILD=...    # the id of your test server; without it, all servers
zysu run
```

The log shows the address that adds the bot to a server.

## What it has

- **Commands** with typed options, choices, suggestions, groups and translations.
- **Buttons, menus and forms** that come back as typed values, with signed ids.
- **Dialogs** that wait for a button, a form or a message.
- **Events, tasks and state**, each in its own process, so that a failure stays isolated.
- **A cache** of servers, channels, roles, members and permissions.
- **Shards, rate limits and reconnection**, handled for you.
- **The Discord API**, as typed requests.
- **Tests** of a whole bot without a network.

Most mistakes in a bot, such as a wrong option type or two commands with one name, are compile errors.

## What it is not

- **Complete.** There is no voice, and no text commands such as `!ban`.
- **Distributed.** Cooldowns, state and tasks belong to one program.
- **Free of known problems.** With zysu 0.5.4 and 0.5.5, some unions of your own that hold a Discord record
  [cannot be decoded](GUIDE.md#a-known-problem).
- **Audited or supported.** Expect bugs and breaking changes. There is no roadmap.

## More

- [`GUIDE.md`](GUIDE.md) explains every feature.
- [`examples/hello`](examples/hello) is a good start for a bot of yours.
- [`examples/community`](examples/community) is a larger bot, with queues, forms and an optional database.

## License

Apache 2.0, in [LICENSE](LICENSE). Names and types of the Discord API come from its OpenAPI description, under the license
in [THIRD_PARTY.md](THIRD_PARTY.md).
