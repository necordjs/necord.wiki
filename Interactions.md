# Slash Commands
**Slash Commands** are the new, exciting way to build and interact with bots on **Discord**. With Slash Commands, all you have to do is type `/` and you're ready to use your favorite bot. You can easily see all the commands a bot has, and validation and error handling help you get the command right the first time.

![Slash Commands](https://miro.medium.com/max/700/0*Q5CzShKq5zm3kzcv.png)


## Setting up commands


> **💡 TIP**
>
> Global commands are cached for one hour. New global commands will fan out slowly across all guilds and will only be guaranteed to be updated after an hour. Guild commands update instantly. As such, we recommend you use guild-based commands during development and publish them to global commands when they're ready for public use.
>
>


Create `app.commands.ts` file and add method with `SlashCommand` decorator.

```typescript
import { Injectable } from '@nestjs/common';
import { Context, SlashCommand } from 'necord';
import { CommandInteraction } from 'discord.js';

@Injectable()
export class AppCommands {
    @SlashCommand('ping', 'Ping-Pong Command')
    public async onPing(@Context() [interaction]: [CommandInteraction]) {
        return interaction.reply({ content: 'Pong!' });
    }
}
```

## Command Options

Use the option decorator to define a parameter in a slash command, let's create the `LengthDto` class:

```typescript
export class LengthDto {
    @StringOption({
        name: 'text',
        description: 'Your text',
        required: true
    })
    text: string;
}
```

It has only one basic properties. Thereafter we can use the newly created DTO inside the `AppCommands`:

```typescript
import { Injectable } from '@nestjs/common';
import { Context, SlashCommand, Options } from 'necord';
import { CommandInteraction } from 'discord.js';
import { LengthDto } from './dtos/length.dto';

@Injectable()
export class AppCommands {
    ...
    @SlashCommand('length','Get length of text')
    public async onLength(@Context() [interaction]: [CommandInteraction], @Options() { text }: LengthDto) {
        return interaction.reply({ content: `Length of your text ${text.length}` });
    }
}
```

List of all built-in option decorators:

| Decorator         | Return type               |
|-------------------|---------------------------|
| StringOption      | `string`                    |
| NumberOption      | `number`                    |
| IntegerOption     | `number`                    |
| BooleanOption     | `boolean`                   |
| UserOption        | `User`                      |
| MemberOption      | `GuildMember`               |
| ChannelOption     | `Channel`                   |
| RoleOption        | `Role`                      |
| MentionableOption | `GuildMember`, `User`, `Role `|

## Group and Subgroups

> For those developers looking to make more organized and complex groups of commands, look no further than subgroups and groups.

Use `SlashGroup` decorators on class-level `(Group)` and method-level `(SubGroup)`:

```typescript
import { SlashGroup, SlashCommand } from 'necord';

@SlashGroup('utils', 'Utils group')
export class UtilsCommands {
    @SlashCommand('ping', 'Ping-Pong Command')
    public async onPing(...) {
        ...
    }

    @SlashGroup('string', 'Commands with string utils')
    @SlashCommand('length', 'Get length of text')
    public async onLength(...) {
        ...
    }
}
```

After the registration commands, the bot will process `/utils ping` and `/utils string length` commands.

## Automatic registering

All commands specified with Necord can be composited and automatically registered in Discord, just update `NecordModule`
configuration at `AppModule`! 

Set `registerApplicationCommands` to **true** or **Guild ID**, whichever you want, like here:

```typescript
import { NecordModule } from 'necord';
import { Module } from '@nestjs/common';
import { Intents } from 'discord.js';

@Module({
    imports: [
        NecordModule.forRoot({
            token: process.env.DISCORD_TOKEN,
            registerApplicationCommands: process.env.NODE_ENV === 'DEVELOPMENT' ? 'DEV_GUILD_ID' : true,
            intents: [Intents.FLAGS.GUILDS, Intents.FLAGS.GUILD_MESSAGES, Intents.FLAGS.DIRECT_MESSAGES]
        })
    ],
    providers: [...]
})
export class AppModule {}
```

## Permissions
TODO, use [Nest Guards](https://docs.nestjs.com/guards) instead [Discord Permissions](https://docs.nestjs.com/guards)

## Autocomplete
TODO

## Sample
Check out [samples](https://github.com/SocketSomeone/necord/tree/master/sample/02-slash-commands) for more information!

# Context Menus
**User commands** and **message commands** are now live! These commands appear on context menus for users and messages, with more to come in the future.

## User Commands

**User commands** are application commands that appear on the context menu (right click or tap) of users. They're a great way to surface quick actions for your app that target users.

```typescript
@UserCommand({ name: 'Get avatar' })
public async getUserAvatar(@Context() [interaction]: [ContextMenuInteraction], @Options('user') user: User) {
     return interaction.reply({
          embeds: [
          new MessageEmbed()
               .setTitle(`Avatar ${user.username}`)
               .setImage(user.displayAvatarURL({ size: 4096, dynamic: true }))
          ]
     });
}
```

If all goes well, you should see something like this:

![User Command](https://i.imgur.com/flpESLP.png)

## Message Commands

**Message commands** are application commands that appear on the context menu (right click or tap) of messages. They're a great way to surface quick actions for your app that target messages.

```typescript
@MessageCommand({ name: 'Copy Message' })
public async copyMessage(@Context() [interaction]: [ContextMenuInteraction], @Options('message') message: Message) {
     return interaction.reply({ content: message.content });
}
```

If all goes well, you should see something like this:

![Message Command](https://i.imgur.com/AaB71Ur.png)

## Sample
Check out [samples](https://github.com/SocketSomeone/necord/tree/master/sample/03-context-menus) for more information!

# Message Components
**Message components** — we'll call them "components" moving forward—are a framework for adding interactive elements to the messages your app or bot sends. They're accessible, customizable, and easy to use.

There are several different types of components; this documentation will outline the basics of this new framework and each example.

## Buttons
**Buttons** are interactive components that render on messages. They can be clicked by users, and send an [interaction](https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-object) to your app when clicked.

<img src="https://support.discord.com/hc/article_attachments/1500019725621/buttons.png" alt="Buttons" width="500" />

```typescript
@Button('BUTTON')
public onButton(@Context() [interaction]: [ButtonInteraction]) {
    return interaction.reply({ content: 'Button clicked!' });
}
```

## Select Menus
**Select menus** are another interactive component that renders on messages. On desktop, clicking on a select menu opens a dropdown-style UI; on mobile, tapping a select menu opens up a half-sheet with the options.

<img src="https://support.discord.com/hc/article_attachments/4403374488087/mceclip0.png" alt="Select Menu" width="500" />

```typescript
@SelectMenu('SELECT_MENU')
public onSelectMenu(@Context() [interaction]: [SelectMenuInteraction], @Options() options: string[]) {
    return interaction.reply({ content: `Your selected color - ${options.join(' ')}` });
}
```

## Sample
Check out [samples](https://github.com/SocketSomeone/necord/tree/master/sample/04-message-components) for more information!