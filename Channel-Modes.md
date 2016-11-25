#Meanings of channel modes

##Flags
Most channel modes are simple on/off flags.

* ```+A```, admins only

    Only admins will be able to join. This channel mode can only be set by server admins.

* ```+c```, no color

    All colour codes in messages are stripped.

* ```+C```, no ctcp

    Block CTCP messages except CTCP ACTION messages.

* ```+d```, no nick-changes

    People on the channel will not be able to change nicks.

* ```+D```, no action

    Block CTCP ACTION messages.

* ```+E```, no kicks

    Chanops will not be able to ```KICK``` users from this channel.

* ```+F```, free target

    Allow other channels ops to set ```+f```targetting this channel without them being ops in this channel.

* ```+g```, free invite

    Allow any user to invite others.

* ```+G```, no caps

   Prevent messages that are more than 50% in caps to be sent to the channel. Messages shorter than 10 characters are ignored.

* ```+i```, invite only

    Users need to be invited to join the channel unless they are in the invite-exempt list.

* ```+J```, no auto-rejoin

    Prevent automatic rejoin on kick. Users will not be able to rejoin immediately after being kicked.

* ```+K```, no repeat

    Messages that are the same as the last message sent to the channel will be blocked.

* ```+L```, large lists

    Allows the ban/exempt/invite-exempt/quiet lists to exceed the normal limit.

* ```+m```, moderated

    Only those with voice or higher can send messages to the channel.

* ```+M```, immune

    Opers cannot be kicked from the channel. May be set by server admins regardless of channel status. Users will not be able to see this mode at all. This channel mode can only be set by server admins.

    Opers may still be kicked from the channel by services or any other u-lined server.

* ```+n```, no external messages

    You need to be in the channel to send messages. Recommended.

* ```+O```, opers only

    Only opers can join the channel. This channel mode can only be set by opers.

* ```+p```, private

    Disables ```KNOCK``` on channel.

* ```+P```, permanent

    Even if all users leave the channel, it will still remain. This channel mode can only be set by opers.

* ```+Q```, no forward

    Users cannot be forwarded to the channel.

* ```+r```, registered users only

    Only registered users may join the channel.

* ```+s```, secret

    Channel will not be shown in a users ```WHOIS``` channel list, nor will it show up in a ```LIST``` response.

* ```+S```, ssl only

    Only users connected via SSL may join the channel.

* ```+t```, topic lock

    Only half-ops or higher may change the topic. Recommended.

* ```+T```, no notices

    Prevents ```NOTICE``` from being sent to the channel.

* ```+z```, op moderated

    Messages blocked by ```+m```, ```+b```, or ```+q```, will be seen by operators.

* ```+u```, hidden ban/quiet

    Only half-ops or higher will be able to see the ban/quiet lists.

##Settings
A bunch of channel modes take a single parameter to alter a channel setting.

* ```+a```, admin

    ```MODE <channel> +a <nick>```

    Grants the channel admin status.

* ```+f```, forward to

    ```MODE <channel> +f <target>```

    Sets the channel forwarding target. Will only work if the user is a chanop in target, or target has mode ```+F```.

* ```+h```, half-op

    ```MODE <channel> +h <nick>```

    Grants channel half-op status.

* ```+j```, join throttle

    ```MODE <channel> +j <count>:<time>```

    Limits the number of users who can join the channel in a certain time period.

* ```+k```, key

    ```MODE <channel> +k <key>```

    Sets a key you need to join the channel.

* ```+l```, limit

    ```MODE <channel> +l <limit>```

    Sets a higher limit to the number of users allowed to join the channel.

* ```+o```, chanop

    ```MODE <channel> +o <nick>```

    Grants channel operator status.

* ```+v```, voice

    ```MODE <channel> +v <nick>```

    Grants channel voice status.

* ```+y```, owner

    ```MODE <channel> +y <nick>```

    Grants channel owner status.

##Lists
There are a couple of different lists maintained with channel modes, such as the ban-, exempt-, invite-exempt-, and quiet-lists.

You can get the current list for a channel by doing:

```MODE <channel> +<mode>```

Where the mode is either ```b```, ```e```, ```I```, or ```q```.

You can add to a list by doing:

```MODE <channel> +<mode> <item>```

And you can remove from a list by doing:

```MODE <channel> -<mode> <item>```

For more details about what ```item``` above can look like, see the ```extbans``` documentation.

* ```+b```, bans

    This maintains the channel ban list. A user on this list will not be able to join the channel. Or if they are already in the channel, they will not be able to speak or change nick. Unless they are also voice or higher.

* ```+e```, exempts

    This maintains the channel exemptions list. Users in this list will not be subject to either ```+b``` or ```+q```.

* ```+I```, invite-exempts (invex)

    This maintains the channel invite exemptions list. Users in this list will be able to join the channel even if the channel has mode ```+i```, and they were not invited.

* ```+q```, quiets

    This maintains the channel quiet list. Users in this list will not be able to speak or change nick. Unless they are also voice or higher.