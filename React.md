This command tells the bot to react to all messages in the channel with specific reactions."!kifo react list" to list channels, where the command is active.
## Usage
### Syntax
`!kifo react <on/off> <emote1> <optional_emote2> ... <optional_emoten>`

`!kifo react list`

`!kifo react`

### Parameters
`<on/off>` - Specify, if you want to turn off the auto reactions.
> if `on`, provide emotes to react with.
> if `off`, end the command (emotes will be ignored).

`<emote1>` - If you are turning ON the auto reaction, you need to specify at least one emote to react with.
> Examples: `❤️`, `:heart:`

`<optional_emote2> ... <optional_emoten>` - Optional arguments, if you want bot to react with more than one emote per message.
* If you try to set up more than 20 reactions, you will receive a `Too many reactions!` reply _(also don't set it up in spammy channels, please)_.

***

`list` - Will instead throw a list of channels, where the auto reactions are enabled _(it's alpha version currently, will output a single Embed in the future)_

***

* If there are no parameters, the command will check, if auto reacts are enabled in the current channel.

### Output
For `!kifo react`:
* If it's enabled:
> react is already ON!
* If it's disabled:
> react is OFF. Type `!kifo react <on/off> <emote1> <optional_emote2> ... <optional_emoten>` to set it up.


For `!kifo react on ❤️`:
> it's ON!

For `!kifo react off`:
> it's OFF!

For `!kifo react list`:
> List of channels, where the command is active:

> `list of #text-channels`
* Currently every channel is listed in a separate message, making it a spammy, and slow command. Use it in #bot-spam channels only. I will fix it _someday_.

## Permissions
This command can **only** be executed by **administrators**.