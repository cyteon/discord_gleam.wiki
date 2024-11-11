# Getting started

Create a new gleam project
```sh
gleam new my_bot
```
```sh
cd my_bot
```

Install discord_gleam
```sh
gleam add discord_gleam
```

Run a bot
```gleam
import discord_gleam/discord/intents
import discord_gleam
import logging

fn main() {
  logging.configure()

  let bot = discord_gleam.bot("YOUR TOKEN", intents.Intents(message_content: True, guild_messages: True))
  discord_gleam.run(bot, [])
}
```