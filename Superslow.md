Enable Super slow-mode (longer than 6 hours) for channels where you need it.
## Usage
### Syntax
`!kifo superslow <time_period> [0 to turn it off]`

`!kifo superslow list`

`!kifo superslow`

### Parameters
`<time_period>` - Specify for how long you wish to set up Super slow-mode.
* If `0`, the Super slow-mode will be disabled.
* The value must be between 6 hours and 1 year (unless it's 0)

***

`list` - Will instead throw a list of channels, where the Super slow-mode is enabled _(it's alpha version currently, will output a single Embed in the future)_

***

* If there are no parameters, the command will check, if Super slow-mode is enabled in the current channel.

### Output
For `!kifo superslow`:
* If it's enabled:
> Super slow-mode is already set here to `<time_period>`!
* If it's disabled:
> Super slow-mode is NOT activated. Type `!kifo superslow <time_period> [0 to turn it off]` to set it up.


For `!kifo superslow 0`:
> Super slow-mode is successfully disabled.
* If there was no slow-mode enabled, an alternative message will pop:
> this channel does not have super slow-mode. Maybe you already deleted it?

For `!kifo superslow <time_period>`:
> set Super slow-mode to `<time_period>`
* If there is already Super slow-mode enabled for the exact same `<time_period>`, it will show an alternative message:
> it's already set to `<time_period>`!
* If there is already Super slow-mode enabled with different `<time_period>`, it will be overridden with:
> Super slow-mode was already activated. It is now set to `<time_period>`

For `!kifo superslow list`:
> List of channels, where the command is active:

> `list of #text-channels`
* Currently every channel is listed in a separate message, making it a spammy, and slow command. Use it in #bot-spam channels only. I will fix it _someday_.

## Permissions
This command can **only** be executed by **administrators**.