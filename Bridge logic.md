# Bridge logic

This document explains how we want the bridge to work, and why we made things how they are.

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


