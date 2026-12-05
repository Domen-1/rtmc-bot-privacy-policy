# RTMC_bot — Server Members Intent use case

## Mute system (staff log channel)

A moderator mutes a member with `/mute`. The bot applies a Discord timeout and keeps the mute active beyond the 28-day timeout limit by looking the member up by ID and re-applying the timeout. If the muted member leaves and rejoins, `GUILD_MEMBER_ADD` lets the bot re-apply the mute immediately.

![Mute log](mute-log.png)

## Spam trap (staff log channel)

A member who posts in the honeypot channel is looked up by ID, muted, and their recent messages are deleted.

![Spam trap log](trap-log.png)
