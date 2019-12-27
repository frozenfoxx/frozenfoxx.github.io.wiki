# Overview
[IRC](https://en.wikipedia.org/wiki/Internet_Relay_Chat) is a simple protocol for Internet-based chat.

# Commands
* __/names:__  list channel users.
* __/join [chan]:__  joins a channel.
* __/join [chan] [password]:__ joins a channel with a password.
* __/msg [nick]:__  privately message a user.

# Freenode
## Create a Channel
* `/join [channelname, i.e #someproject]`
* `/msg ChanServ REGISTER [channelname]`
* `/msg ChanServ OP [channelname] [yournick]`

## Destroy a Channel
* `/msg ChanServ DROP [channelname]`
* `/msg ChanServ DROP [channelname] [confirmation code]`

## Dump Nick Info
* `/msg nickserv info`

## Manage Bans
* `/mode [#channel] b`: check the ban list

## Set Topic
* `/msg ChanServ TOPIC [channelname] [topic]`

## Update Nick Email
* `/msg nickserv set email [user@domain.here]`
* `/msg nickserv set hidemail on`