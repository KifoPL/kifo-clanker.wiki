This command lists `<x>` messages with most reactions from `<other_channel>`.

Type `ping` if you want to mention authors.

**Beware!** Due to the way Discord API works, if there are more than 100 messages in your time-span, only the last 100 messages will be checked.
## Usage
### Syntax
`!top <x> <time_period> <other_channel> <reaction> <optional_ping>`

### Parameters
* `<x>` - The amount of places you want to display. Cannot be greater than 100.
* `<time_period>` - The time period, from which the bot caches messages (**Beware!** Due to the way Discord API works, if there are more than 100 messages in your time-span, only the last 100 messages will be checked). Cannot be greater than 14 days.
* `<other_channel>` - Specify, where is the bot supposed to calculate top posts from.
* `<reaction>` - Specify, which reaction the bot is supposed to count.
* `<optional_ping>` - Whether or not you want to mention authors in messages.
* * Type `ping` if you want to mention authors.

### Output
For `!kifo top 3 7d #gallery-of-kenoc :voteUpvote: ping`:
* Every place has 4 messages - Title, Message Content, First Attachment, Link to the original post
> Check out the [output](https://discord.com/channels/698075892974354482/770029837477216266/816817592370200627) on The Galactic Republic Discord Server.

## Permissions
This command can **only** be executed by **administrators**.