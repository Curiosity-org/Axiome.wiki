This section explains how IDs for events, users, messages and everything should be mapped between Matrix and Discord.

# About platforms IDs

## Discord Snowflakes

Discord uses numbers called [Snowflakes](https://discord.com/developers/docs/reference#snowflakes) to manage IDs, which is the same as twitter.

A snowflake contains a date and data linked to what process generated the snowflake.

Everything on Discord has an ID linked to it, in the same format, but you need to know what type of data is associated to that ID (text channel, user, message).
Some ID can be used only with other ID (for example, you can get a message with its ID only if you know the channel where the message has been sent).

# Matrix events

Matrix uses a radically different approach about IDs.
IDs in the Matrix protocol can be sepparated in two categories:

## User, Space and Room IDs

For now, user, room and space ids follows this format:
- `@<username>:<homeserver>` for users;
- `!<roomid>:<homeserver>` for rooms and spaces where `<homeserver>` is the one that created the room/space first;

## Event IDs


