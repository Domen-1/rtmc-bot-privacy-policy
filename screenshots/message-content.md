# RTMC_bot — Message Content Intent use case

## Archiving a forum post (/archive)

The bot reads the text and attachments of a catalog post and re-posts them in the archive forum. Metadata at the top links to the original post. Everything below the divider is the copied content of the original message.

![Archived post](archive.png)

## Link rewriting in staff replies

The bot re-uploaded a design's files (first message). A staff member replies with the post text containing old file links. The bot reads the reply's text and returns it with the links replaced by the new files' links ("Links replaced: 2 of 2").

![Link rewriting](relink.png)

## Forum statistics (/stat)

Counts posts, messages, words and characters per forum category and per author, which requires reading message text.

![Forum statistics](stats.png)

## Spam trap log

When the honeypot channel is triggered, the deleted spam messages are shown to staff in the log channel (the spam link is blurred here).

![Spam trap log](trap-log.png)
