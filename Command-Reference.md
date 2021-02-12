## Developer commands
### Ping
#### `!ping`
Check the bot's latency.

### Uptime
#### `!uptime`
Check how long it's been since the last time the bot logged in.

### Version
#### `!version`
Get the bot's version number.

## Moderator commands
### Mute User
#### `!mute user duration reason`
Temporarily restrict a user's ability to send messages. This action is recorded in the mod log.

- **user:** The user you want to mute. Can be a name, mention, or ID.
- **duration:** How long the mute should last.
- **reason (optional):** The reason this user is being muted.

### Unmute User
#### `!unmute user reason`
Restore a muted user's ability to send messages. This action is recorded in the mod log.

- **user:** The user you want to unmute. Can be a name, mention, or ID.
- **reason (optional):** The reason this user is being unmuted.

### Add Strike
#### `!strike user reason`
Give a strike to a user. This action is recorded in the mod log.

- **user:** The user you want to give a strike to. Can be a name, mention, or ID.
- **reason (optional):** The reason this user is getting a strike.

### Pardon Strike
#### `!pardon case reason`
Remove a strike from a user. This action is recorded in the mod log.

- **case:** The case number for the strike you want to remove.
- **reason (optional):** The reason this strike is being removed.

### Ban User
#### `!ban user [--purge, -p] reason`
Ban a user from the server. This action is recorded in the mod log.

- **user:** The user you want to ban. Can be a name, mention, or ID.
- **--purge, -p:** Purge all messages from this user in the last 24 hours.
- **reason (optional):** The reason this user is being banned.

### Unban User
#### `!unban user reason`
Unban a user from the server. This action is recorded in the mod log.

- **user:** The user you want to unban. Can be a name, mention, or ID.
- **reason (optional):** The reason this user is being unbanned.

### Edit Reason
#### `!reason case reason`
Edit the reason for an infraction. This action is recorded in the mod log.

- **case:** The case number for the infraction you want to update.
- **reason:** The new reason you want to add.

### User History
#### `!history user`
Check a user's history of mutes, strikes, and bans. Add the `--logs` flag to show logs for each action.

- **user:** The user you want to look up. Can be a name, mention, or ID.

### Purge Messages
#### `!purge count author`
Bulk delete messages in the current channel. Optionally filter by author.

- **count:** The number of messages to delete.
- **author (optional):** Only delete messages from this user. Can be a name, mention, or ID.

### Archive Channel
#### `!archive channel`
Send a channel to the Archives category. Using the command with no arguments will archive the current channel.

- **channel (optional):** The channel you want to archive. Can be a name, mention, or ID.

### Lock Channel
#### `!lock channel`
Lock a channel so regular members can't send messages.

- **channel (optional):** The channel you want to lock. Can be a name, mention, or ID.

### Unlock Channel
#### `!unlock channel`
Unlock a channel so regular members can send messages again.

- **channel (optional):** The channel you want to unlock. Can be a name, mention, or ID.

## Info commands
### Help
#### `!help command`
Get a list of available commands. Optionally learn more about a command.

- **command (optional):** The command you want to learn about.

### Invite
#### `!invite`
Get the server's invite link.

### User Info
#### `!user user`
Get information about a user.

- **user (optional):** The user you want to learn about. Can be a name, mention, or ID.

### Role Info
#### `!role role`
Get information about a role.

- **role (optional):** The role you want to learn about. Can be a name, mention, or ID.

### Channel Info
#### `!channel channel`
Get information about a channel.

- **channel (optional):** The channel you want to learn about. Can be a name, mention, or ID.

### Server Info
#### `!server`
Get information about the server.

### Caps
#### `!caps`
Get the server's member and presence caps.

## Fun commands
### Game Idea
#### `!gameidea`
Get a randomly-generated game idea.

### Roll Dice
#### `!roll count dice`
Roll up to 7 gaming dice.

- **count:** The number of dice to roll, up to a maximum of 7.
- **dice:** The type of dice to roll: d4, d6, d8, d10, d12, or d20.

### Flip Coin
#### `!coin`
Flip a coin.

### Magic 8-Ball
#### `!8ball question`
Ask the Magic 8-Ball a yes/no question.

- **question:** A yes/no question.

## Job Board commands
### Post Job
#### `$job`
Post a paid job opportunity on the job board.

### Post Portfolio
#### `$portfolio`
Post your portfolio and availability on the job board.

### Post Unpaid Gig
#### `$unpaid`
Post an unpaid gig on the job board.

### Remove Post
#### `$remove post`
Remove a post from the job board.

- **post:** The ID of the post you want to remove.