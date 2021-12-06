<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

<p align="center">
    A Discord bot framework built on top of  <a href="https://discord.js.org/#/" target="_blank">Discord.js</a> and <a href="https://nestjs.com/" target="_blank">Nest.js</a> for advanced and amazing bots.
</p>
<p align="center">
    <a href='https://img.shields.io/npm/v/necord'><img src="https://img.shields.io/npm/v/necord" alt="NPM Version" /></a>
    <a href='https://img.shields.io/npm/l/necord'><img src="https://img.shields.io/npm/l/necord" alt="NPM License" /></a>
    <a href='https://img.shields.io/npm/dm/necord'><img src="https://img.shields.io/npm/dm/necord" alt="NPM Downloads" /></a>
    <a href='https://img.shields.io/github/last-commit/SocketSomeone/necord'><img src="https://img.shields.io/github/last-commit/SocketSomeone/necord" alt="Last commit" /></a>
</p>

## About

This package uses the best of the NodeJS world under the hood. [Discord.js](https://github.com/discordjs/discord.js) is the most powerful
library for creating bots and [Nest.js](https://github.com/nestjs) is a progressive framework for creating well-architectured applications.
This module provides fast and easy way for creating Discord bots and deep integration with your NestJS application.

**Features**

- Simple. Easy to use.
- Ability to create custom decorators.
- Interact with Discord (Slash Commands, Context Menus, Message Components, Listeners).
- Full support of NestJS guards, interceptors, filters and pipes!

## Installation

**Node.js 16.6.0 or newer is required.**

```bash
$ npm i necord discord.js
$ yarn add necord discord.js
$ pnpm add necord discord.js
```

## Usage
Once the installation process is complete, we can import the `NecordModule` into the root `AppModule`:
```typescript
import { NecordModule } from 'necord';
import { Module } from '@nestjs/common';
import { Intents } from 'discord.js';

@Module({
  imports: [
    NecordModule.forRoot({
      token: 'DISCORD_BOT_TOKEN',
      intents: [Intents.FLAGS.GUILDS, Intents.FLAGS.GUILD_MESSAGES, Intents.FLAGS.DIRECT_MESSAGES]
    })
  ],
  providers: []
})
export class AppModule {}
```

### `On` and `Once` decorators

Then create `app.update.ts` file and add `On`/`Once` decorators for handling Discord API events:

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { On, Once } from 'necord';

@Injectable()
export class AppUpdate {
    private readonly logger = new Logger(AppUpdate.name);

    @Once('ready')
    public onReady(@Context() client: Client) {
        this.logger.log(`Bot logged in as ${client.user.username}`);
    }
}
```
| Decorator | Description                                                            |
|-----------|------------------------------------------------------------------------|
| `On`      | Adds the listener function for the discord event.                      |
| `Once`    | Adds a **one-time** listener function for the discord event.           |

### `Context` decorator
Whenever you need to handle any event data, use the `Context` decorator:
```typescript
@On('messageCreate')
public async onMessageCreate(@Context() message: Message) {
    if (message.author.bot) return;

    this.logger.log(`New message from ${message.author.username}`);

    if (message.content.startsWith('!ping')) {
        return message.reply('Pong!');
    }
}
```
## More information
* Nest JS - https://docs.nestjs.com
* Discord JS - https://discord.js.org
* Discord API - https://discord.com/developers/docs