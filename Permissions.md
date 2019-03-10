## General

```yaml
bat.admin (Full permission to use the plugin)
bat.help (Usage of /bat help)
bat.modules (Usage of /bat modules)
bat.lookup (Usage of /bat lookup <player>)
bat.lookup.ip (Usage of /bat lookup <ip>)
bat.lookup.displayip (Show IP in lookup)
bat.import (Use /bat import)
```

## Modules

**THE PERMISSIONS BELOW MUST ALWAYS BE GRANTED OTHERWISE THE PLAYER WILL NOT HAVE ACCESS TO THAT COMMAND**

(Just having the grantall permissions etc. is not enough!)

```yaml
bat.ban (Use /ban command)
bat.ban.global (Use /gban. Also gives access to /ban on ALL servers, but only if above permission also present!)

bat.banip (Use /banip)
bat.banip.global (Use /gbanip.  Also gives access to /banip on ALL servers, but only if above permission also present!)

bat.tempban (Use /tempban)
bat.tempban.global (Use /gtempban.  Also gives access to /tempban on ALL servers, but only if above permission also present!)

bat.tempbanip (Use /tempbanip)
bat.tempbanip.global (Use /gtempbanip.  Also gives access to /tempbanip on ALL servers, but only if above permission also present!)

bat.mute (Use /mute command)
bat.mute.global (Use /gmute command.  Also gives access to /mute on ALL servers, but only if above permission also present!)

bat.muteip (Use /muteip command)
bat.muteip.global (Use /gmuteip command.  Also gives access to /muteip on ALL servers, but only if above permission also present!)

bat.unban (Use /unban command)
bat.unban.global (Use /gunban command.  Also gives access to /unban on ALL servers, but only if above permission also present!)

bat.unbanip (Use /unbanip command)
bat.unbanip.global (Use /gunbanip command.  Also gives access to /unbanip on ALL servers, but only if above permission also present!)

bat.kick (Use /kick command)
bat.kick.global (Use /gkick comamnd. Also gives access to /kick on ALL servers, but only if above permission also present!)
```

**PERMISSIONS FOR FINER CONTROL**

```yaml
bat.<command>.<server> (Gives access to that command for a specified server. But only if the bat.<command> permission is already granted!)

bat.<command>.global (Gives access to that command on ALL servers. But only if the bat.<command> permission is already granted! Also gives access to the global version of the command, i.e. /gban)

bat.grantall.<server> (Gives access to all moderation commands on a specified server (i.e. ban, mute etc.). But only if the bat.<command> permission is already granted!)

bat.grantall.<global> (Gives access to all moderation commands on ALL servers (i.e. ban, mute etc.). But only if the bat.<command> permission is already granted!)

bat.<module>.broadcast (Allows this player to see broadcasts when a certain module of BAT is used. I.e. bat.ban.broadcast, bat.comment.broadcast, bat.warn.broadcast etc.)

bat.<module>.exempt (Makes this player immune to the specified module. I.e. bans, kicks, comments, warns etc.)
```

**OTHERS**

```yaml
bat.comment.create (Use /comment command)
bat.comment.clear (Clear comments)

bat.warn (Use /warn)
```