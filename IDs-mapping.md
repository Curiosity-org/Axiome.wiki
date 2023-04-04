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

[For now](https://github.com/matrix-org/matrix-spec-proposals/pull/1228), user, room and space ids follows this format:
- `@<username>:<homeserver>` for users;
- `!<roomid>:<homeserver>` for rooms and spaces where `<homeserver>` is the one that created the room/space first.

User ID, Space ID and Room ID never changes.

## Event IDs

(Almost) Everything on Matrix happen in the form of events: these are little chunk of information, linked to the history of a room which can contain: messages, membership information, but also room state changes (renaming, changing picture).

The events that are possible are specified in the form of [modules](https://spec.matrix.org/v1.6/client-server-api/#modules).
Modules that will be used by the bot are the following:

- [Instant Messaging](https://spec.matrix.org/v1.6/client-server-api/#instant-messaging);
- [Rich replies](https://spec.matrix.org/v1.6/client-server-api/#rich-replies) (for... replies);
- [Typing notifications](https://spec.matrix.org/v1.6/client-server-api/#typing-notifications) (because they should be easy to forward from Discord to Matrix);
- [User and Room Mentions](https://spec.matrix.org/v1.6/client-server-api/#user-and-room-mentions);
- [Sticker Messages](https://spec.matrix.org/v1.6/client-server-api/#sticker-messages);
- [Spaces](https://spec.matrix.org/v1.6/client-server-api/#spaces);
- [Event replacements](https://spec.matrix.org/v1.6/client-server-api/#event-replacements) (for messages edition);
- [Reference relations](https://spec.matrix.org/v1.6/client-server-api/#reference-relations) (for example polls...).

In a far future, it should be possible to implement [VoIP](https://spec.matrix.org/v1.6/client-server-api/#voice-over-ip).

When writing this, some element features are based on not-merged MSC, for example Polls, see the [Pull request](https://github.com/matrix-org/matrix-spec-proposals/pull/3381) for more informations.

There is two variations of events: most events are stored in the room history, which means they are linked one to each other, and other are ephemeral events, which are not stored in the graph history of the room and are immediately forgotten by the server.
For example, messages are stored in the graph and typing notifications are ephemeral events.

### Message events

Message events are events used to send data in an human-readable format.

Each message event can be only of one `msgtype`, which are described here [in the Matrix spec](https://spec.matrix.org/v1.6/client-server-api/#voice-over-ip).
For example, you cannot send a message with a text __and__ an image like on Discord, you need to send a message with an image and a message with the text.
