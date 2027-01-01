# A guide to zycord

The [README](README.md) has the first bot. This guide covers the rest.

- **Basics:** [projects](#projects), [what is checked, and when](#what-is-checked-and-when),
  [testing](#testing)
- **Commands:** [options](#options), [suggestions](#suggestions), [groups](#groups),
  [commands from data](#commands-from-data), [limits and permissions](#limits-and-permissions),
  [context](#context), [help](#categories-and-help), [menu commands](#menu-commands)
- **Answers:** [answers](#answers), [time limits](#time-limits), [errors](#errors),
  [mentions](#mentions), [text](#text)
- **Actions:** [messages](#messages), [webhooks](#webhooks), [people and channels](#people-and-channels),
  [the Discord API](#the-discord-api)
- **Interaction:** [waiting](#waiting), [confirmations and pages](#confirmations-and-pages),
  [buttons](#buttons), [menus](#menus), [forms](#forms), [layouts](#layouts)
- **The bot:** [events and intents](#events-and-intents), [the cache](#the-cache), [tasks](#tasks),
  [provided values](#provided-values), [state](#state), [wrappers](#wrappers), [HTTP](#interactions-over-http)
- **Settings:** [`@Bot.app`](#settings-of-botapp), [`BotConfig`](#configuration), [shards](#shards),
  [the log](#the-log)

## Projects

A larger bot has one file per command. A folder is a package, and `@Bot.app` accepts packages:

```text
src/main.sz                   import commands ... @Bot.app(commands: [commands], events: [events])
src/commands/ban.sz
src/commands/admin/purge.sz   /purge: subfolders are included and do not change names
src/events/welcome.sz
```

These examples are in the repository:

| Folder | |
|---|---|
| `examples/hello` | the smallest bot |
| `examples/three_ways` | the three ways to make commands |
| `examples/community` | queues, forms, events, a task and an optional database |
| `examples/greeter` | reads messages, which needs a privileged intent |

At start the bot registers its commands with Discord, and only sends what changed. The log says so: `commands: added
/hello`. Discord keeps one list per bot, so commands that are not in the program are **removed**, and logged before
that. The "Launch" command of an app with an Activity stays.

Every annotation is in [src/zycord/bot.sz](src/zycord/bot.sz), with its options.

## What is checked, and when

| When | What |
|---|---|
| **at compile time** | types of options, menus, forms and events; names, descriptions and their limits; permissions, languages and channel kinds; the order of options; the numbers of commands and options that Discord allows; duplicate commands and buttons; the `{}` and the size of a `custom_id`; the times of tasks; errors without an answer |
| **when the bot opens** | the same for commands from `made:`, and time zones |
| **on each use** | values, seals and the size of answers |

All errors are shown at once, each at its annotation:

```
src/commands/extra.sz:5:3: declaration error: app: commands.Extra.ban: /ban is already the command of
commands.Admin.ban; give one of them another name
  5 |   @Bot.command
    |   ^
```

The checks of the second row run before anything is sent to Discord. Run them in a test:

```elixir
from zycord import { Bot, BotTest }

mod Ping do
  # Is the bot there?
  @Bot.command
  pub fn ping() :: String, do: "pong"
end

@Bot.app(commands: [Ping])
mod PingTest do
  test "the bot opens" do
    BotTest.close(BotTest.open(PingTest))
  end
end
```

## Options

```elixir
from std.codec import { Decode }
from zycord import { Answer, Bot, Member }

mod Reason do
  pub type Reason =
    | :spam
    @Bot.label("Was rude to others")
    | :rude
  derive Decode
end

mod Warnings do
  # Warns somebody.
  @Bot.command(name: "warn", names: [{:pt_br, "avisar"}], abouts: [{:pt_br, "Avisa alguém."}])
  pub fn warn(
    # Who is warned.
    @Bot.option who: Member,
    # Why.
    @Bot.choice why: Reason,
    # How many points it costs.
    @Bot.option(min: 1, max: 10) points: Int = 1,
    # Something to say with it.
    @Bot.option(max: 200) text: String?
  ) :: Answer do
    Answer.say("#{Member.name(who)}: #{why}, #{points} points. #{if (text == nil), do: "", else: text}")
  end
end
```

- The types are `String`, `Int`, `Float`, `Bool`, `User`, `Member`, `Role`, `GuildChannel`, `Mentionable` (a person
  or a role) and `Attachment`.
- `T?` or a default makes an option optional. Required ones come first.
- `Member` refuses people who left the server; `User` accepts them.
- The comment above a command or option is its description. `about:` replaces it, `name:` replaces the name, and
  `names:` and `abouts:` translate them.

| `@Bot.option` | |
|---|---|
| `min:`, `max:` | the range of an `Int`, or the length of a `String` |
| `min_float:`, `max_float:` | the range of a `Float` |
| `kinds:` | the kinds of channel, as `[:guild_text]` |
| `files:` | the kinds of file, as `["image", ".pdf"]` |
| `suggest:` | a function with [suggestions](#suggestions) |

`@Bot.choice` takes a union of atoms, up to 25, with `derive Decode`. `@Bot.label` gives the text of each one.

## Suggestions

For many or changing choices, a function suggests some while the person types:

```elixir
from zycord import { Bot }

mod Songs do
  # Plays a song.
  @Bot.command
  pub fn play(
    # Its name.
    @Bot.option(suggest: Songs.known) song: String
  ) :: String do
    "Now: #{song}"
  end

  @Bot.suggests
  pub fn known(@Bot.typed text: String) :: [String] do
    List.filter(["Aquarela", "Asa Branca"], fn one -> String.contains?(one, text) end)
  end
end
```

The person can still send any text, so the command has to check it. `Suggestion.text(name, value)` shows `name` and
sends `value`.

## Groups

`commands:` of a group names modules or packages. The functions of its own module belong to it too.

```elixir
from zycord import { Bot }

mod Skip do
  # Goes to the next song.
  @Bot.command
  pub fn skip() :: String, do: "Next!"
end

@Bot.group("queue", about: "The songs that wait")
mod Queue do
  # Takes all of them away.
  @Bot.command
  pub fn clear() :: String, do: "The queue is empty."
end

@Bot.group("music", about: "Songs in this server", commands: [Skip, Queue])
mod Music do
  # Stops the song.
  @Bot.command
  pub fn stop() :: String, do: "Stopped."
end

@Bot.app(commands: [Music])
mod Main do
end
```

These are `/music stop`, `/music skip` and `/music queue clear`. With `import commands.music`, `commands: [music]` takes
every command in the folder `commands/music`.

A command inside a group is not a command on its own, even when `commands:` of the bot includes its folder. Discord
allows two levels, and a command with subcommands cannot be used alone: the bot does not open with a `/music`.

## Commands from data

Commands can also be values, made from a list, a file or a database:

```elixir
from zycord import { Bot, Command, Group, Option, Options }

mod Shop do
  pub fn commands() :: {:ok, [Command]} | {:error, String} do
    let buys = List.map([{"tea", 3}, {"cake", 7}], fn one ->
      let {thing, price} = one

      Command.new(
        thing,
        "Buys #{thing}.",
        fn given -> "#{thing} for #{Options.int(given, "count") * price} coins" end,
        options: [Option.int("count", "How many.", min: 1, max: 9)]
      )
    end)

    {:ok, [Group.new("shop", "Buys things.", buys)]}
  end
end

@Bot.app(made: Shop.commands)
mod Main do
end
```

The function of `made:` runs when the bot opens, and an `{:error, why}` stops it. All limits, groups and tests work the
same, but the compiler cannot check these commands. Reading an option with the wrong name or type ends that use.

| `Option` | |
|---|---|
| `text`, `int`, `float`, `bool` | values |
| `user`, `member`, `role`, `mentionable`, `channel`, `file` | things of Discord |
| `choice` | fixed choices, as pairs of value and label |

Options are required unless `required: false`. Read them with `Options.text`, `Options.int` and so on, and optional ones
with `Options.maybe(given, "who", User)`.

## Limits and permissions

```elixir
from zycord import { Bot, Member }

mod Moderation do
  # Bans somebody.
  @Bot.command(permissions: [:ban_members], needs: [:ban_members], where: [:server], cooldown: {3, 60000, :user})
  pub fn ban(
    # Who leaves.
    @Bot.option who: Member
  ) :: String do
    "#{Member.name(who)} is gone."
  end
end
```

These work in `@Bot.command`, `@Bot.user_command` and `@Bot.message_command`:

| | |
|---|---|
| `permissions:` | who can **see** the command. Server admins can change it in the settings |
| `where:` | `:server`, `:bot_dm` and `:private`. The bot checks it too |
| `installs:` | `:server` and `:user` |
| `nsfw: true` | only in age-restricted channels |
| `category:` | see [help](#categories-and-help) |

These work in buttons, menus and forms too. The bot checks them on **each use**, and tells the person which one failed:

| | |
|---|---|
| `needs:` | permissions of the person in this channel |
| `bot_needs:` | permissions of the bot. They are also in the address that installs it |
| `roles:` | ids of roles; one of them is enough |
| `owner_only: true` | `owners:` of `BotConfig`, or the owners that Discord reports |
| `cooldown: {3, 60000, :user}` | 3 uses in any minute, per `:user`, `:server`, `:channel` or for `:everybody` |
| `most_at_once: {1, :user}` | one running use at a time |

Use both `permissions:` and `needs:` for anything that cannot be undone. Cooldowns are in memory: a restart forgets
them, and two programs count separately.

## Context

`@Bot.context here: Context` says who uses the bot, and where:

```elixir
from zycord.model import { Flags }
from zycord import { Bot, Context }

mod Who do
  # Says what the bot knows of you.
  @Bot.command
  pub fn whoami(@Bot.context here: Context) :: String do
    let member = here.member
    let name = if (member == nil or member.nick == nil), do: here.user.username, else: "#{member.nick}"
    let place = if (here.guild == nil), do: "in a conversation", else: "in a server"
    let may = if (Context.may?(here, [:ban_members])), do: "may ban", else: "may not ban"
    let bot = if (Flags.has?(here.bot_permissions, :send_messages)), do: "may speak", else: "may not speak"

    "#{name}, #{place}, #{may}. The bot #{bot}."
  end
end
```

| | |
|---|---|
| `user` | the account, the same everywhere |
| `member` | the person in this server, with their roles and permissions. `nil` outside of servers |
| `guild`, `channel`, `place` | the server, the channel, and `:guild`, `:bot_dm` or `:private_channel` |
| `locale`, `guild_locale` | the language of the person, and of the server |
| `message` | the message with the button or menu |
| `installed` | the `server` and the `user` that installed the bot |
| `bot_permissions` | what the bot may do here |
| `Context.may?(here, [...])` | whether the person has all these permissions here |
| `Context.owns?(here, product)` | whether the person or server owns a product of the app |

## Categories and help

`Help` is a ready-made `/help`. Add it to your commands:

```elixir
from zycord import { Bot }
from zycord.help import { Help }

mod Coin do
  # Throws a coin.
  @Bot.command(category: "Fun")
  pub fn coin() :: String, do: "It is standing."
end

@Bot.app(commands: [Coin, Help])
mod Main do
end
```

It shows the commands that the person may use there, by category, only to them. It uses the translations of the
commands. `category:` of a group applies to its commands. Commands that server admins restricted in the settings still
appear, because only Discord knows about that.

To write your own, take a `CommandList`:

```elixir
from zycord.commands import { Declared }
from zycord import { Answer, Bot, CommandList, Context, Text }

mod Ours do
  # What there is here for you.
  @Bot.command
  pub fn help(@Bot.context here: Context, @Bot.context commands: CommandList) :: Answer do
    let lines = List.map(CommandList.usable(commands, here), fn one ->
      "#{Text.mention(commands, one)} #{Declared.about_in(one, here.locale)}"
    end)

    Answer.whisper(String.join(lines, "\n"))
  end
end
```

It has `usable`, `by_category` and `find`.

## Menu commands

These appear in the menu of a person or a message:

```elixir
from zycord.model import { Message, User }
from zycord import { Answer, Bot }

mod Clicked do
  @Bot.user_command("High five")
  pub fn high_five(@Bot.target who: User) :: String, do: "High five, #{who.username}!"

  @Bot.message_command("Quote")
  pub fn quoted(@Bot.target message: Message) :: Answer, do: Answer.whisper("> #{message.content}")
end
```

## Answers

A command returns a `String`, an `Embed`, an `Answer`, or `:ok` to say nothing, as after a button.

```elixir
from zycord.model import { Embed }
from zycord.rest import { Upload }
from zycord import { Answer, Bot }

mod Files do
  # Sends the numbers of today, only to who asks.
  @Bot.command
  pub fn numbers() :: Answer do
    let file = %Upload{name: "numbers.csv", bytes: Binary.from_string("day,count\n1,20\n")}

    Answer.with(Answer.with(Answer.whisper("Here they are."), %Embed{title: "Today", description: "20"}), file)
  end
end
```

| | |
|---|---|
| `Answer.say(x)` | everybody sees it |
| `Answer.whisper(x)` | only the person who asked sees it |
| `Answer.change(x)` | replaces the message of the button |
| `Answer.with(answer, y)` | adds one thing |
| `Answer.modal(Report, "Title", to)` | opens a [form](#forms) |
| `Answer.mentioning(answer, who)` | who is [notified](#mentions) |

`x` is a text, an `Embed`, or a list of components (a [layout](#layouts)). `y` is an `Embed`, a list of up to five
buttons, a menu, a file (`Upload`), a poll or a component.

An answer that exceeds the limits of Discord is not sent. The log says why, and the person gets an error message.

## Time limits

Discord waits **3 seconds** for a first answer, and then accepts more for **15 minutes**. If a function is slow, defer
first:

```elixir
from zycord import { Answer, Bot, Context }

mod Reports do
  # Counts everything.
  @Bot.command
  pub fn report(@Bot.context here: Context) :: Answer do
    let _ = Context.defer(here)
    let count = slowly()
    let _ = Context.say(here, "I counted.")

    Answer.say("There are #{count}.")
  end

  fn slowly() :: Int, do: 42
end
```

| Already said | What the returned value, or `Context.say`, does |
|---|---|
| nothing | it is the answer |
| `Context.defer(here)` | it replaces "thinking..." |
| something | it is a new message |

- `defer: :everybody` or `defer: :only_you` in the annotation defers before the function runs.
- A function that says nothing within `answer_ms`, 2.5 s, is stopped. The person is told, and it is logged.
- `Context.edit` and `Context.delete` change the first answer.
- `Context.defer_change(here)` is for a button whose message will change: the person sees nothing until then.

## Errors

A function can return `{:ok, answer}` or `{:error, why}`. A `String` as `why` is shown only to the person who asked. For
other types, one function turns them into answers:

```elixir
from zycord import { Answer, Bot }

mod Bank do
  # Pays somebody.
  @Bot.command
  pub fn pay(
    # How much.
    @Bot.option(min: 1) amount: Int
  ) :: {:ok, String} | {:error, {:too_poor, Int}} do
    if (amount > 100), do: {:error, {:too_poor, 100}}, else: {:ok, "Paid #{amount}."}
  end
end

@Bot.app(commands: [Bank])
mod Main do
  @Bot.on_error
  pub fn answer(why: {:too_poor, Int}) :: Answer do
    let {:too_poor, most} = why

    Answer.whisper("You have only #{most}.")
  end
end
```

An error that `answer` does not handle does not compile.

Each use runs in its own process. If it fails, the others continue, the failure is logged, and the person gets a
message. `words:` in `@Bot.app` changes these messages: see `Trouble`.

## Mentions

Mentions in an answer notify **nobody** by default, because the text may come from a user. Say who is notified:

```elixir
from zycord.model import { Id, User }
from zycord import { Answer, Bot }

mod Calls do
  # Calls somebody.
  @Bot.command
  pub fn come(
    # Whom.
    @Bot.option who: User
  ) :: Answer do
    Answer.mentioning(Answer.say("<@#{Id.show(who.id)}>, come here!"), {:only, [who.id], []})
  end
end
```

The choices are `:nobody`, `{:only, users, roles}` and `:all`. Never use `:all` with text of a user.

## Text

`Text` writes the markdown of Discord:

```elixir
from zycord.model import { Id, User }
from zycord import { Bot, Text }

mod Since do
  # Says how old an account is.
  @Bot.command
  pub fn since(
    # Whose.
    @Bot.option who: User
  ) :: String do
    "#{Text.mention(who)} is #{Text.bold(Text.escape(who.username))}, here since #{Text.time(Id.made_at(who.id), style: :relative)}."
  end
end
```

It has `bold`, `italic`, `underline`, `strike`, `spoiler`, `code`, `code_block`, `quote_of`, `heading`, `small`, `list`,
`numbered`, `link`, `time` and `mention`. They do not escape their text: pass user text through `Text.escape` first.

## Messages

`Chat` sends messages that are not an answer, as from an event or a task:

```elixir
from zycord.rest import { Rest }
from zycord.model import { Embed }
from zycord import { Bot, Chat, Text }
from zycord.gateway.events import { MessageCreate }

mod Hello do
  @Bot.on
  pub fn hello(@Bot.event event: MessageCreate, @Bot.rest rest: Rest) :: :ok do
    let message = event.message

    if (message.content == "hello" and message.author.bot != true) do
      let _ = Chat.reply(rest, message, "Hello, #{Text.escape(message.author.username)}!")
      let _ = Chat.react(rest, message, "👋")
      let _ = Chat.send(rest, message.author, %Embed{title: "Welcome", description: "This is only for you."})

      :ok
    else
      :ok
    end
  end
end
```

| | |
|---|---|
| `Chat.send(rest, to, what)` | `to` is a channel, a thread, a person or a webhook, or the id of a channel or person |
| `Chat.reply(rest, message, what)` | does not notify the author |
| `Chat.edit`, `Chat.delete` | messages of the bot; `delete` also others, with permission |
| `Chat.react`, `Chat.pin`, `Chat.unpin` | |
| `Chat.history(rest, channel, most, first, step)` | reads back from the last message |

`what` is a text, an `Embed`, an `Answer` or a `NewMessage`. Each call waits for Discord and returns a `Result`. They
stop if the calling process ends.

`Chat.history` folds over messages, and requests 100 at a time as needed:

```elixir
from zycord.rest import { Rest }
from zycord.model import { Message, User }
from zycord import { Bot, Chat, Context }

mod Counting do
  # How much somebody wrote here lately.
  @Bot.command(defer: :everybody)
  pub fn wrote(
    # Who.
    @Bot.option who: User,
    @Bot.context here: Context,
    @Bot.rest rest: Rest
  ) :: String do
    let channel = here.channel

    if (channel == nil) do
      "There is nothing here."
    else
      let step = fn message: Message, count: Int ->
        {:more, if (message.author.id == who.id), do: count + 1, else: count}
      end

      case Chat.history(rest, channel.id, 1000, 0, step) do
        {:ok, count} -> "#{count} of the last 1000."
        {:error, _} -> "I cannot read this channel."
      end
    end
  end
end
```

## Webhooks

A webhook needs no bot, only its address:

```elixir
from zycord import { Chat, Hook }
from zycord.rest import { Rest, RestConfig }

mod Deploys do
  pub fn tell(address: String, version: String) :: Result(:ok, String) do
    let rest = Rest.open(%RestConfig{})

    with {:ok, hook} <- Hook.read(address) do
      case Chat.send(rest, hook, "Deployed #{version}.") do
        {:ok, _} -> {:ok, :ok}
        {:error, _} -> {:error, "Discord did not take it"}
      end
    end
  end
end
```

Open one `Rest` per program, not one per message.

## People and channels

```elixir
from zycord.rest import { Rest }
from zycord import { Bot, Member, People }

mod Quiet do
  # Lets somebody be quiet for a while.
  @Bot.command(needs: [:moderate_members], bot_needs: [:moderate_members], where: [:server])
  pub fn quiet(
    # Who.
    @Bot.option who: Member,
    # For how many minutes.
    @Bot.option(min: 1, max: 1440) minutes: Int,
    @Bot.rest rest: Rest
  ) :: String do
    case People.timeout(rest, who, minutes * 60000, reason: "asked by a moderator") do
      {:ok, _} -> "#{Member.name(who)} is quiet."
      {:error, _} -> "Discord did not let me."
    end
  end
end
```

- `People` has `ban`, `unban`, `kick`, `timeout`, `end_timeout`, `rename`, `add_role` and `remove_role`. Each takes a
  `Member`, or a server and a person.
- `Server` has `new_channel`, `change_channel`, `delete_channel` and `permit`.
- `reason:` goes to the audit log.

## The Discord API

`zycord.rest` has a function for each operation of the Discord API, by topic: `Messages`, `Members`, `Channels`,
`Guilds`, `Roles` and more. They make requests, and `Rest.ask` sends them:
`Rest.ask(rest, Messages.poll_expire(channel, id))`. The types are in `zycord.model`.

- Requests wait for the rate limits of Discord, up to `wait_ms` of `RestConfig`.
- Use one `Rest` for the whole program. In a bot, take it with `@Bot.rest rest: Rest`.
- `RestError` says what happened. Only after `:unsure` and `:server` may the request have run.
- `Rest.send_and_forget(rest, request)` does not wait, and continues if the calling process ends.

These modules follow the official OpenAPI description of Discord. Where it may grow, values that this version does not
know come as `{:unknown, code}` or `{:other, json}`.

An edit distinguishes three cases: `nil` leaves a field, `:clear` empties it, and `{:to, value}` sets it.

`zycord.gateway` can be used without the rest of the framework: see `Shards`.

### A known problem

With zysu 0.5.4 and 0.5.5, a union of your own cannot be decoded from JSON when an alternative holds a single record of
`zycord.model`, as in `type Saved = {:role, Role} | :nothing` with `derive Decode`. It fails with "unexpected end of JSON"
or "missing field". Bots do not need this to work with Discord; it matters if you save such a union yourself.

Put the record inside one of your own: a `SavedRole` with a field `role: Role`, and `{:role, SavedRole}` in the union. This
changes the JSON: the record is then under `"role"`, and not beside the tag.

## Waiting

A function can wait for a button, a form, or an event in the same server:

```elixir
from zycord.components import { Buttons }
from zycord.gateway.events import { MessageCreate }
from zycord import { Answer, Bot, Context, Wait }

mod Order do
  # Asks what you want.
  @Bot.command(most_at_once: {1, :user})
  pub fn order(@Bot.context here: Context) :: String do
    let drink = Wait.press(here, 30000, fn to ->
      Answer.with(Answer.say("Tea or coffee?"), [Buttons.primary("Tea", {to, "tea"}), Buttons.primary("Coffee", {to, "coffee"})])
    end)

    case drink do
      :late -> "Another day, then."
      {:ok, press} -> named(press.here, String.join(press.values, ""))
    end
  end

  fn named(here: Context, drink: String) :: String do
    let mine = fn event: MessageCreate -> event.message.author.id == here.user.id end
    let name = Wait.event(here, MessageCreate, mine, 30000, asking: fn -> Context.say(here, "For whom?") end)

    case name do
      :late -> "One #{drink}, for nobody."
      {:ok, event} -> "One #{drink} for #{event.message.content}."
    end
  end
end

@Bot.app(commands: [Order], intents: [:guild_messages], message_content: true)
mod Main do
end
```

- `to` is new each time, so old buttons reach nobody. Only the person who used the command can press, unless
  `anybody: true`.
- Answer a press through `press.here`. Otherwise nothing changes for the person.
- `asking:` runs once the function is listening, so that no reply is missed.
- `Wait.form(here, Report, "Title", 60000)` opens a form and returns the record in `form`. It must be the first answer.
  It returns `{:wrong, why}` when a field is invalid.
- The bot must receive the event: through a function with `@Bot.on`, or `intents:`.

While it waits, the function counts in `most_runs`, and a restart loses the dialog. For anything longer, use
[a button with values](#buttons).

## Confirmations and pages

```elixir
from zycord.model import { Embed }
from zycord import { Answer, Bot, Confirm, Context, Pages }

mod Notes do
  # Deletes your notes.
  @Bot.command
  pub fn forget(@Bot.context here: Context) :: Answer do
    case Confirm.ask(here, "Delete all of your notes?") do
      :yes -> Answer.whisper("They are gone.")
      :no -> Answer.whisper("Nothing was deleted.")
      :late -> Answer.whisper("You did not say, so nothing was deleted.")
    end
  end

  # Shows your notes, one by one.
  @Bot.command
  pub fn notes(@Bot.context here: Context) :: :ok do
    Pages.show(here, List.map(["milk", "bread"], fn one -> %Embed{title: one} end))
  end
end
```

`Confirm.ask` waits `within_ms:`, 60 s by default, and takes other labels in `yes:` and `no:`. `Pages.show` takes answers,
texts or embeds, and removes its buttons after two minutes without use.

## Buttons

```elixir
from zycord.model import { Id, User }
from zycord.components import { Buttons }
from zycord import { Answer, Bot, Context }

mod Poll do
  # Asks something.
  @Bot.command
  pub fn poll(@Bot.context here: Context) :: Answer do
    let yes = Buttons.success("Yes", {"vote", 7, "yes"})
    let close = Buttons.secondary("Close", {"close", here.user.id})

    Answer.with(Answer.say("Pizza?"), [yes, close])
  end

  @Bot.button("vote:{poll}:{choice}")
  pub fn vote(poll: Int, choice: String) :: Answer, do: Answer.whisper("Poll #{poll}: #{choice}.")

  @Bot.button("close:{by}")
  pub fn close(by: Id(User), @Bot.context here: Context) :: Answer do
    if (here.user.id == by), do: Answer.change("Closed."), else: Answer.whisper("Only who asked may close it.")
  end
end
```

The values of `{"vote", 7, "yes"}` go into the button and come back typed. They can be `String`, `Int`, `Bool` or `Id`, up
to four, and 100 characters in all. For more data, store it and put its id in the button. Buttons still work after a
restart.

`Buttons` has `primary`, `secondary`, `success`, `danger` and `link`, and also `with_emoji` and `disabled`. A button takes
the same limits as a command (`needs:`, `cooldown:` and so on).

### Seals

Clients can send any `custom_id`, so the bot signs its own with HMAC-SHA256. The signature takes 23 of the 100 characters.

- It **proves** that this bot wrote these values for this kind of component.
- It **does not prove** who pressed. Anyone who sees a button can press it. To limit it to one person, put their id in
  it and compare, as `close` does.
- It **does not prove** that this is the first press, or that the values are still current.

`@Bot.button("page:{n}", sealed: false)` handles buttons made with `Buttons.unsealed`, whose values anyone can forge.

The key is `DISCORD_KEY`. Without it, it comes from the token, and a new token invalidates old buttons.

## Menus

```elixir
from zycord.model import { Role }
from zycord import { Answer, Bot }
from zycord.components import { Menus }

mod Roles do
  # Shows a menu.
  @Bot.command
  pub fn roles() :: Answer, do: Answer.with(Answer.say("Which ones?"), Menus.roles("roles", max: 3))

  @Bot.select("roles")
  pub fn picked(@Bot.picked roles: [Role]) :: Answer do
    Answer.whisper(String.join(List.map(roles, fn one -> copy one.name end), ", "))
  end
end
```

`Menus.users`, `Menus.roles`, `Menus.mentionables` and `Menus.channels` give the objects, one or a list. `Menus.words` has
your own texts, made with `Menus.option("Small", "s")`, and gives a `String`. That comes from the client, so check that it
is one of yours.

## Forms

A record is a form. `Answer.modal` opens it, and the record comes back:

```elixir
from std.codec import { Decode }
from zycord.model import { Id, User }
from zycord import { Answer, Bot, Member }

mod Report do
  pub struct
    @Bot.field("What happened", lines: :many, min: 10, max: 1000)
    text: String,
    @Bot.field("How many times", min: 1)
    times: Int = 1,
    @Bot.field("I want to hear how it ended")
    tell_me: Bool = false
  derive Decode
end

mod Reporting do
  # Tells the moderators about somebody.
  @Bot.command
  pub fn report(
    # About whom.
    @Bot.option who: Member
  ) :: Answer do
    Answer.modal(Report, "Report", {"report", who.user.id})
  end

  @Bot.modal("report:{who}")
  pub fn sent(who: Id(User), @Bot.form report: Report) :: Answer do
    Answer.whisper("Thank you. #{report.times} times, about #{Id.show(who)}.")
  end
end
```

A field is a `String`, `Int`, `Float`, `Bool`, a union of atoms, `User`, `Role`, `GuildChannel`, `Mentionable`,
`Attachment`, or a list of those that are picked. A form has 1 to 5 fields. Limits are checked again when it comes back.

| `@Bot.field("Label", ...)` | |
|---|---|
| `min:`, `max:` | the length of a `String`, the range of an `Int`, or the size of a list |
| `lines: :many` | a large text box |
| `about:`, `hint:` | a description, and the text of an empty field |

## Layouts

A list of components makes a whole message. Such an answer has no other text or embeds:

```elixir
from zycord import { Answer, Bot }
from zycord.model import { Container, TextDisplay }

mod About do
  # Says what this bot is.
  @Bot.command
  pub fn about() :: Answer do
    let title = {:text_display, %TextDisplay{content: "# A bot"}}
    let text = {:text_display, %TextDisplay{content: "It is written in zysu."}}

    Answer.say([{:container, %Container{accent_color: 0x3366FF, components: [title, text]}}])
  end
end
```

## Events and intents

```elixir
from std.io import { Log }
from zycord import { Bot }
from zycord.model import { Id }
from zycord.gateway.events import { GuildMemberAdd }

mod Welcome do
  @Bot.on
  pub fn joined(@Bot.event event: GuildMemberAdd) :: :ok do
    Log.info("somebody came to #{Id.show(event.guild_id)}")
  end
end
```

The type of the parameter selects the event. They are all in `zycord.gateway.events`.

The bot asks for the intents that its events need. The log lists them, and says which ones must be enabled in the
developer portal:

```text
intents: guild_members
intent guild_members is privileged: turn on "Server Members Intent" in the page of the app
```

- The text of messages needs `message_content: true` in `@Bot.app`, a privileged intent.
- The events of a server are handled one at a time, in order.
- `@Bot.context how: Arrival` says in `missed` whether the event happened while the bot was disconnected.

## The cache

The bot remembers its servers from events, so reading them needs no request:

```elixir
from zycord.cache import { Cache, View }
from zycord.model import { GuildChannel }
from zycord import { Answer, Bot, Context }
from zycord.gateway.events import { ChannelUpdate }
from std.io import { Log }

mod Watching do
  # Says how many channels there are here.
  @Bot.command
  pub fn channels(@Bot.context here: Context, @Bot.cache cache: Cache) :: Answer do
    let guild = here.guild
    let view = if (guild == nil), do: nil, else: Cache.view(cache, guild)

    case view do
      nil -> Answer.whisper("I do not know this server yet.")
      found -> Answer.say("#{List.length(View.channels(found))} channels")
    end
  end

  # The cache changed already, and `was` is what it had before.
  @Bot.on
  pub fn renamed(@Bot.event _event: ChannelUpdate, @Bot.before was: GuildChannel?) :: :ok do
    if (was != nil), do: Log.info("it was called #{was.name}")
    :ok
  end
end

@Bot.app(commands: [Watching])
mod Watcher do
end
```

| | |
|---|---|
| `Cache.get(cache, id)` | a server, channel, role, emoji, sticker, person or message, or `nil` |
| `Cache.get(cache, server, person)` | a member |
| `Cache.look(...)` | the same as `{:fresh, x}`, `{:stale, x}` or `:absent`. Stale things may have changed during a disconnection |
| `Cache.view(cache, server)` | an immutable snapshot of a server |
| `Cache.permissions(cache, server, channel, person)` | what somebody may do in a channel |
| `Cache.members`, `presence`, `voice`, `me` | |
| `Cache.get_or_ask(cache, rest, id)` | asks Discord for what is missing. Simultaneous calls share one request |

By default it keeps all that the intents of the bot keep up to date, and the log says what. It never adds intents.
`cache: [:channels, :roles]` in `@Bot.app` keeps only those, and `cache: [:none]` nothing.

`BotConfig.cache` is a `CacheOptions`. By default there are at most 100,000 members, 50,000 presences and 10,000 messages
in the whole program, and presences and messages take at most 16 MB each. Beyond that the least recently used ones go.
`members_idle_ms`, `presences_idle_ms` and `messages_idle_ms` also remove what is not used for that long.

It does not keep the last message id of a channel, the reactions of a message, or archived threads. Permissions are
`:absent` in channels that the bot cannot see.

## Tasks

```elixir
from std.io import { Log }
from zycord import { Bot }

mod Daily do
  @Bot.at("0 9 * * 1", zone: "America/Sao_Paulo")
  pub fn monday() :: :ok, do: Log.info("a new week")

  @Bot.every(60000)
  pub fn minute() :: :ok, do: Log.debug("one more minute")
end

@Bot.app(tasks: [Daily])
mod Main do
end
```

`@Bot.every` takes milliseconds. `@Bot.at` takes five cron fields (minute, hour, day, month and weekday) and a time zone.

- A task never runs twice at once. If it fails, it runs again at its next time.
- Runs missed while the program was off are skipped.
- When clocks change, a task with a fixed hour runs once that day. One with `*` in the hour follows real time.
- Two programs with the same bot both run it.

## Provided values

`@Bot.provides` makes a value that other functions receive with `@Bot.asks`:

```elixir
from std.os import { Counter }
from zycord import { Bot }

mod Uses do
  @Bot.provides(once: :bot)
  pub fn counter() :: Counter, do: Counter.new()

  # How many times this was asked.
  @Bot.command
  pub fn count(@Bot.asks(Uses.counter) counter: Counter) :: String, do: "#{Counter.add(counter, 1)} times"
end
```

`once: :bot` makes it once when the bot opens, and `once: :run` once per use. `close:` runs at the end of that life, also
after a failure or a timeout. Such a function can ask for other values and, with `:run`, for a `Context`. If a value for
the bot cannot be made, the bot does not open.

## State

Keep state in a `GenServer`. `Rooms` runs one per key, started on first use. Here, a queue per server:

```elixir
from std.os import { GenServer }
from zycord import { Bot, Context }
from zycord.model import { Guild, Id }
from zycord.processes import { Rooms }
from std.os.GenServer import { Init, Step }
from std.os.Processes import { ExitReason }

mod Queue do
  pub type Msg = {:add, String, Reply(Int)} | {:clear, Reply(:ok)}

  @Bot.provides(once: :bot, close: Rooms.close)
  pub fn rooms() :: Rooms(Id(Guild), Msg) do
    Rooms.start(
      %GenServer.Server{init: &init/1, handle: &handle/2, terminate: &terminate/2},
      idle_ms: 1800000,
      most: 5000
    )
  end

  fn init(_guild: Id(Guild)) :: Init([String]), do: {:ok, []}

  fn handle(msg: Msg, songs: [String]) :: Step([String]) do
    case msg do
      {:add, song, asker} ->
        reply asker, List.length(songs) + 1
        {:cont, songs ++ [song]}

      {:clear, asker} ->
        reply asker, :ok
        {:cont, []}
    end
  end

  fn terminate(_why: ExitReason, _songs: [String]) :: :ok, do: :ok

  # Puts a song in the queue.
  @Bot.command(where: [:server])
  pub fn add(
    # Its name.
    @Bot.option song: String,
    @Bot.context here: Context,
    @Bot.asks(Queue.rooms) queue: Rooms(Id(Guild), Msg)
  ) :: String do
    let guild = here.guild

    if (guild == nil) do
      "This is for a server."
    else
      case Rooms.request(queue, guild, fn asker -> {:add, song, asker} end) do
        {:ok, place} -> "#{song} is number #{place}."
        {:error, _} -> "Try again in a moment."
      end
    end
  end
end
```

- `Rooms.request` asks and waits; `Rooms.cast` does not wait.
- A room that fails restarts **empty**, and the others are not affected. After `restarts:` failures in `within_ms:` it
  waits for the next request.
- A room unused for `idle_ms:` ends. Save its state in `terminate` and load it in `init`: a new room for the same key
  starts only after the old one ended.
- There are at most `most:` rooms. Beyond that, requests get `{:error, :full}`.

A key can be any id, or a pair. This is a cart per person in each server:

```elixir
from std.os import { GenServer }
from zycord import { Bot, Context }
from zycord.processes import { Rooms }
from zycord.model import { Guild, Id, User }
from std.os.GenServer import { Init, Step }
from std.os.Processes import { ExitReason }

mod Cart do
  pub type Owner = {Id(Guild), Id(User)}

  pub type Msg = {:put, String, Reply([String])}

  @Bot.provides(once: :bot, close: Rooms.close)
  pub fn carts() :: Rooms(Owner, Msg) do
    Rooms.start(%GenServer.Server{init: &init/1, handle: &handle/2, terminate: &terminate/2}, idle_ms: 600000)
  end

  fn init(_owner: Owner) :: Init([String]), do: {:ok, []}

  fn handle(msg: Msg, things: [String]) :: Step([String]) do
    let {:put, thing, asker} = msg
    let all = things ++ [thing]

    reply asker, copy all
    {:cont, all}
  end

  fn terminate(_why: ExitReason, _things: [String]) :: :ok, do: :ok

  # Puts something in your cart.
  @Bot.command(where: [:server])
  pub fn put(
    # What.
    @Bot.option thing: String,
    @Bot.context here: Context,
    @Bot.asks(Cart.carts) carts: Rooms(Owner, Msg)
  ) :: {:ok, String} | {:error, String} do
    let guild = here.guild

    if (guild == nil) do
      {:error, "This is for a server."}
    else
      case Rooms.request(carts, {guild, here.user.id}, fn asker -> {:put, thing, asker} end) do
        {:ok, all} -> {:ok, "In your cart: #{String.join(all, ", ")}"}
        {:error, _} -> {:error, "Try again in a moment."}
      end
    end
  end
end
```

`Service` is the same for a single `GenServer`: `Service.start`, `request`, `cast` and `close`.

## Wrappers

`around:` wraps a command, or everything when it is in `@Bot.app`:

```elixir
from std.io import { Log }
from zycord import { Bot, Outcome, Turn }

mod Ping do
  # Is the bot there?
  @Bot.command(around: [Ping.named])
  pub fn ping() :: String, do: "pong"

  pub fn named(turn: Turn, next: (Turn) -> Outcome) :: Outcome do
    Log.info("#{turn.owner} runs")
    next(turn)
  end
end
```

If the wrapper does not call `next`, its result is the answer.

## Testing

`BotTest` runs a bot without a network, from the JSON that Discord sends to the one that it receives:

```elixir
from zycord.testing import { Said }
from zycord.components import { Buttons }
from zycord import { Answer, Bot, BotTest }

mod Shop do
  # Shows the shop.
  @Bot.command
  pub fn shop() :: Answer, do: Answer.with(Answer.say("Tea?"), [Buttons.primary("Buy", {"buy", "tea"})])

  @Bot.button("buy:{thing}")
  pub fn buy(thing: String) :: String, do: "You have #{thing}."
end

@Bot.app(commands: [Shop])
mod ShopTest do
  fn texts(said: [Said]) :: [String], do: List.map(said, fn one -> one.text end)

  test "somebody buys tea" do
    let bot = BotTest.open(ShopTest)
    let said = BotTest.command(bot, "shop")

    assert texts(said) == ["Tea?"]
    assert List.flat_map(said, fn one -> texts(BotTest.press(bot, one, "Buy")) end) == ["You have tea."]
    # A button that the bot did not make.
    assert texts(BotTest.press_id(bot, "buy:gold")) == ["This is no longer valid. Use the command again."]
    BotTest.close(bot)
  end
end
```

| | |
|---|---|
| `command(bot, name, options)` | uses a slash command, as `"music queue add"` |
| `user_command`, `suggestions` | a command in the menu of a person, and suggestions for an option |
| `press`, `pick`, `fill` | uses a button, a menu or a form of something that the bot said |
| `press_id`, `pick_id`, `fill_id` | the same with any `custom_id`, as a malicious client |
| `event(bot, name, json)`, `task(bot, "Daily.monday")` | |
| `know(bot, %Place{channels: [{200, "general"}]})` | puts a server in the cache |
| `said(bot)` | what the bot said since the last call |

- `by: %Person{id: 7, may: [:ban_members]}` says who acts.
- `until: 1` returns after one answer while the function goes on, to test [waiting](#waiting).
- After `BotTest.open` the program cannot reach the real Discord. To test requests, give `rest:` a client with another
  `address`.

## Interactions over HTTP

A bot without events does not need the gateway. Pass what comes to your HTTP server to `Webhook.take`:

```elixir
from zycord import { Running, Webhook }

mod Endpoint do
  # `signature` and `timestamp` are the headers X-Signature-Ed25519 and X-Signature-Timestamp.
  pub fn answer(running: Running, signature: String, timestamp: String, body: Binary) :: {Int, String} do
    let response = Webhook.take(running, signature, timestamp, body)

    {response.status, response.body}
  end
end
```

Get the `Running` from `Bot.start`, and register the commands yourself:

```elixir
from zycord.rest import { Rest, RestConfig }
from zycord import { Bot, BotConfig, Running }

mod Ping do
  # Is the bot there?
  @Bot.command
  pub fn ping() :: String, do: "pong"
end

@Bot.app(commands: [Ping])
mod Main do
  pub fn begin() :: Result(Running, String) do
    with {:ok, config} <- BotConfig.from_env(), {:ok, app} <- Bot.open(Main) do
      let rest = Rest.open(%RestConfig{auth: {:bot, config.token}, address: config.address})

      with {:ok, registered} <- Bot.register(app, config, rest) do
        Bot.start(app, config, rest: rest, registered: registered)
      end
    end
  end
end
```

- Set `DISCORD_PUBLIC_KEY` to the public key of the app. `Webhook.take` verifies signatures with it.
- Give it the raw body, before any parsing.
- Discord gets a 202, and the answers go through the API. So files and `Context.defer` work as usual.
- `owner_only: true` needs `owners:` in `BotConfig`.
- Signatures are valid for `signature_ms:`, 5 minutes. If the clock of the machine is wrong, all are refused, and the log
  says so.
- A repeated interaction is refused. The ids are in the memory of one program: **with several machines behind one
  address, the same request could run once on each.**

## Settings of `@Bot.app`

| | |
|---|---|
| `commands:`, `components:`, `events:`, `tasks:` | modules or packages |
| `made:` | [commands from data](#commands-from-data) |
| `answer_ms: 2500` | time to say something first |
| `run_ms: 840000` | time for a whole use |
| `event_ms: 60000` | the same for events and tasks |
| `most_runs: 1000` | concurrent uses; more are refused with a message |
| `stop_ms: 10000` | time for running functions after a SIGTERM |
| `message_content: false`, `intents: []` | more [intents](#events-and-intents) |
| `cache: []` | what the [cache](#the-cache) keeps |
| `around: []` | [wrappers](#wrappers) |
| `words:` | replaces the messages of `Trouble.words`, as to translate them |
| `details: false` | see [the log](#the-log) |

## Configuration

`BotConfig.from_env()` reads these variables. Only the first is required:

| | |
|---|---|
| `DISCORD_TOKEN` | the token of the bot |
| `DISCORD_KEY` | 32 characters or more, for [seals](#seals) |
| `DISCORD_PUBLIC_KEY` | the public key of the app, for [HTTP](#interactions-over-http) |
| `DISCORD_GUILD` | registers the commands only in this server, where they appear at once. For development |
| `ZYCORD_SHARDS` | see [shards](#shards) |
| `ZYCORD_API` | another address for the API, as a proxy |

`BotConfig` has more fields, as `owners:`, `cache:` and `register: false`.

## Shards

Discord splits the servers of a large bot among several connections, called shards:

| `BotConfig.shards` | `ZYCORD_SHARDS` | |
|---|---|---|
| `:auto` | `auto` | as many as Discord recommends. Changes by itself as the bot grows |
| `{:all, 8}` | `8` | a fixed number, all in this program |
| `{[0, 1, 2], 16}` | `0,1,2/16` or `0-2/16` | some of them; other machines run the rest |

With several machines:

- Each program sees only the servers of its shards. Direct messages come to shard 0.
- Rooms, cooldowns and tasks are per program. Put `@Bot.at` tasks in the program with shard 0.
- All of them share the limit of Discord for starting sessions. Coordinate them with `turns:` of `Bot.run` and your own
  `IdentifyTurns`.
- Let one register the commands, and set `register: false` in the others.

Discord limits the sessions per day, and resets the token of a bot that exceeds it. zycord stops 5 sessions before that. If
sessions keep failing at once, it waits longer each time, and stops when 50 are left.

## The log

It has the names of functions and errors, but no tokens, options or texts of users. The text of a `raise` is left out,
because it may contain them: `details: true` includes it, with its line, for development. Failures of your own `GenServer`s
are reported by zysu with their full text.
