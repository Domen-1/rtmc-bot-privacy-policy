# Privacy Policy for RTMC_bot

RTMC_bot ("the Bot") is a private utility and moderation bot for the RTMC design-catalog community on Discord. It is operated by a single developer (Discord: `@__domen__`, "the operator") and runs only on servers the operator manages. This policy explains what data the Bot processes, why, where it is kept, for how long, and how to request deletion.

## What the Bot processes and why

- **Message content in forum posts and channels.** The Bot reads message text, attachments and embeds to:
  - archive or move forum posts on staff request, re-posting their content into another forum on the same server;
  - make scheduled backups of the main server's forums;
  - calculate forum post statistics (message, word and character counts);
  - let moderators delete messages that match a filter (text pattern, link, attachment, embed, mention);
  - reply with direct links to files posted in designated channels.
- **Spam trap.** When someone posts in the designated honeypot channel, the Bot deletes that user's recent messages and mutes them. Up to 20 of the deleted messages, each shortened to 500 characters, are posted to a staff-only log channel.
- **Moderation.** User IDs, moderator IDs, reasons and timestamps of mutes and trap actions.
- **Server membership.** The Bot looks up members by ID to check staff roles, show names, and re-apply an active mute when a muted user leaves and rejoins the server.

The Bot does not use data for advertising, profiling or selling, and does not use it to train AI or machine-learning models.

## Legal basis (GDPR)

For users in the EU/UK, the legal basis for processing is **legitimate interest**: the Bot cannot run its moderation, archiving and backup features without processing user IDs and, where needed, message content. Data is processed only to the extent these features require.

## What is stored, where, and for how long

All files are JSON or ZIP files on a self-hosted server controlled by the operator. No third-party cloud database is used. Only the operator has access to the server.

| Data | Retention |
|---|---|
| Forum backups of the main server: post titles, author names and IDs, message text, attachments up to 25 MB | Only the 5 most recent snapshots are kept (one every 5 days, about 25 days in total). Older snapshots are deleted automatically. |
| Active mutes: user ID, end time, reason, moderator ID | Deleted automatically when the mute ends |
| Mute history | Up to 100 records per user |
| Spam-trap history: user ID, time, number of deleted messages (not their text), mute length | Up to 200 records per user |
| Archive and move history: thread ID and title, author ID, who performed the action, time | Kept until deleted on request |
| Configuration: role, channel and staff user IDs | While the configuration is in use |
| Technical application logs | Rotated, at most 5 × 5 MB |

Data that the Bot only computes for a single command, such as statistics, converted files and temporary file lists, is not saved and is discarded after the command finishes.

## Who can see the data

- **The operator** has access to all stored files.
- **Server administrators** of the main server can download the latest forum backup through a bot command.
- **Server staff** can see the moderation log channel, including the deleted spam messages it contains.
- Posts that the Bot archives or moves are public on the server like any other post. Their attachments are re-uploaded to a storage channel on the same server.

Data is not sold or shared with third parties. It may be disclosed only if required by law.

## Deleting your data

To request deletion of your data, contact the operator on Discord (`@__domen__`) or ask any administrator of the server to forward your request. Requests are handled manually within 30 days. Content that the Bot posted in Discord channels, such as archived posts and log messages, can be removed by the server staff or the operator on request.

## Children

The Bot is not intended for anyone under Discord's minimum age. Data of such users is deleted on request.

## Changes

This policy may be updated. The current version is always available at this link.

## Contact

Discord: `@__domen__`

*Last updated: December 5, 2026.*
