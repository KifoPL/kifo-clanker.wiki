Displays server stats, or user stats if user provided.
## Usage
### Syntax
`!kifo stats <optional_user>`

### Parameters
`<optional_user>` = ex. `@KifoPL#3358` (User tag), or `289119054130839552` (User ID), or `me`

### Output
For `!kifo stats`:
> Message Embed, that contains the following information:
* Name
* Description, Banner _(if they are set up)_
* Users, Bots and Total Count
* Tier, amount of boosts, and amount of people who boosted throughout server existence
* Region
* Role count
* Voice, Text, Category _(because they sum to total allowed channel amount)_ and Total channels count
* Server creation date, age, current time

For `!kifo stats me`:
> Message Embed, that contains the following information:
* Info - clickable tag, plain-text tag, user id, nickname _(if set)_
* Boost status, boost time _(if applicable)_
* Roles count, highest role, hoisted role _(if applicable)_
* Status
* Account creation date, server join date, the difference between these two. Account age, server age.
* * If joined less then 1 hour after account creation it is tagged as `It could be an alt.`, and `It probably isn't alt.` otherwise.

## Permissions
This command can be executed by **anyone**.