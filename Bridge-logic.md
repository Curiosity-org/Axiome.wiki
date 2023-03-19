# Bridge logic

This document explains how we want the bridge to work, and why we made things how they are.

## User bridging

This section defines how user should be bridge between Discord and matrix.

### Usernames and avatars

#### Matrix -> Discord

This is relatively straightforward as Discord don't allow a lot on this side.

The only thing we can do is showing the username and avatar on the webhook that is used to send images.
We should note that matrix allows per-room avatar and username, which needs to be bridge correctly.

Matrix does not really have username length limit, so we will need to strip the username.

In the same way as discriminators, we might need to show the full username if multiple people shares the same username in a room.

#### Discord -> Matrix

Bridging Discord users to matrix is a lot more flexible than the opposite.

Matrix Appservice can reserve user id range on the homeserver host.
The user id range that will be used is `_discord_{id}`.
With this method, each discord user correspond to one matrix user with an easy conversion.

In a given channel, username and avatars on matrix should be based on the display username and avatars on discord for the given bridged channel (which means server specific usernames and avatars for nitro users are supported).

Usernames on matrix do no need to include the discriminator (for example `Wumpus`) (the four digit number which makes username uniques), except when multiple users with the same usernames talk in the same channel.
In this case, we should use the discriminator (for example `Wumpus#4455`).
There could be cases where the users shares the same discriminator, if they have different usernames but same discriminator and changed the username on the server. In this case, we should show the default name for both users, to prevent attempts to imitate an other user.

### Roles and power levels

Forwarding role color from Discord to Matrix should be possible - I saw it done in some places.

Forwarding every role or basic role info from Discord to Matrix is not really possible in a clean way.

For power level, we could define emojis for each level which will be append to the username in webhooks, for example:

- nothing for default level;
- 🗡 for moderators;
- ⚔ for admins;
- 👑 for owners.

Power levels are also more complex, as different moderation actions can be set to different power levels, so a system like that is not really reliable.

## Forwarding messages

This section defines how we should forward messages from a platform to the other.

### Message author

Go to the user puppeting section to learn more about how we manage users.

### Message content

A message can be relatively complex.

#### Text content

The main thing we want to copy is the text content of the message.

The first thing to translate is formatting.
We are lucky, Discord and Matrix shares the same styling syntax, which is markdown.
This will make translations easier, however there is several issues:

- the supported markdown syntax differes between Discord and Matrix clients:
  - Discord does not supports titles except in forum posts;
  - Matrix supports extra html tags like `img` for custom emojis, and handling this is needed.
- matrix supports [really large messages](https://spec.matrix.org/v1.6/client-server-api/#size-limits) (like, really really larges), while Discord limits message size to 2000 chars for bot users (or bwehooks), so we need to handle big message;
- system messages on Discord might need to be translated manually (for example when an user joins a private thread);
- 


