## The 3-Strike System
Most violations will be handled by giving users a strike. These are cumulative points that expire in 30 days and come with their own secondary effects. Strike 1 and 2 will mute the user for 10 minutes and 1 hour, respectively. If the user accumulates 3 active strikes, the bot will automatically ban them from the server.

Example:
```
!strike @Rando cross-posting in multiple channels
```

## Mutes
There may be times when you want to placate a user but you don't think they deserve a strike yet. For these situations, there is the `!mute` command. This allows you to temporarily restrict a user's ability to send messages in the server.

Example:
```
!mute @TeaEnthusiast 10m trolling
```

## Bans
There may also be times when you see a serious violation that warrants an immediate ban. In these cases, you can use the `!ban` command to ban the user immediately, regardless of how many strikes they have.

Example:
```
!ban @SpookyGhost sharing pirated content
```

> :warning: **NOTE: Please try to always ban users using the `!ban` command. If you Discord's native ban feature, the user will not receive a notification with a link to the Ban Appeals form!**

## Undoing Actions
Whether you're granting a ban appeal or correcting a mistake, there will be times when you want to undo an action. Mutes, strikes, and bans can all be reversed using simple commands.

Examples:
```
!pardon 42 gave user an extra strike
!unmute @TeaEnthusiast wrong user
!unban @SpookyGhost granted appeal
```

## Reasons
It is highly recommended that you add a reason for all of the above actions. However, there may be situations where you don't have time to write a reason. When this happens, the mod log will say `No reason given`. To accommodate these situations, you can use the `!reason` command to retroactively update the reason for an action. You'll need the case number for the incident, which can be found at the bottom of the mod log entry.

Example:
```
!reason 42
```

## User History
There will be times when you want to learn about a user's prior history, if they have any. The `!history` command will show the number of mutes, strikes (including active ones), and bans they have received since joining the server. To see the details for each case, add the `--logs` flag.

```
!history @Rando
!history @ProfessorPlum --logs
```

Another useful tip: You can use the `!user` command to see when a user joined the server, as well as when they joined Discord.

## Deleting Messages
Sometimes you want to clean up a channel after dealing with an incident. You can quickly delete up to 50 messages in bulk using the `!purge` command, and you can even filter by a specific user.

```
!purge 10 @ColonelMustard
```

## Locking Channels
If things are getting out of hand in a channel and you can't keep up, you can use the `!lock` command to keep regular users from sending messages while you take care of business. When you're done, use the `!unlock` command on that same channel to restore permissions.

Note: If you use this command with no arguments, it will lock the current channel. To lock a channel other than the one you're currently in, do `!lock <channel name here>`.

## The Mod Log
The mod log is a channel that tracks the actions taken by moderators in the server. The log currently tracks mutes, strikes, bans, reason edits, and message purges. Each log entry includes the moderator, affected user, reason, case number, and timestamp.

## The Member Log
The member log is channel that tracks when members join and leave the server. Manny will also flag bots and users who are new to Discord.

## Mod Alerts
Currently there is only one mod alert, but it could save you from an unexpected attack: if a large number of new members join the server in a short period of time, Manny will alert all moderators of the unusual activity.