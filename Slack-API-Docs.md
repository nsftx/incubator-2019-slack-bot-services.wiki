## Slack API Implementation provides app developers with options to:
* Send messages (public and private)
* Create schedules (non-repeating and repeating)
* Delete schedules
* Get the list of channels

Some of methods required specific arguments to be passes in order to use them.

### FOR OPTIONAL ARGUMENTS - PASS "null" IF ARGUMENT NOT NEEDED!

### 1. **_Send messages_**

`boolean sendMessage(String channel, String text, String user);`

Method accepts 3 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel on which message will be posted

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

> **OPTIONAL** `String user` -- User to which you want to send message. 

> _**If "user" argument is empty, public message will be sent. Else, private message to that user will be sent.**_

Method returns boolean value which is equal to **TRUE** if message is successfully sent and **FALSE** if sending failed.

### 2. **_Create schedules_**

`String createSchedule(String channel, String text, Date postAt, boolean doRepeat, String user);`

Method accepts 5 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel to which to send message

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

> **REQUIRED** `Date postAt` -- Date and Time at which message will be send

> **REQUIRED** `boolean doRepeat` -- True if message is recurring, False if not.

> **OPTIONAL** `String user` -- User for which to set recurring message. 

> _**"User" argument is used only for recurring messages. If "doRepeat" is set to true, and user is not null, then recurring message will be set for that user. Else if user is null, then recurring message will be set for user that set recurring message.**_

Method returns ID of scheduled message (as String), which means that message is successfully scheduled and that ID can be used to delete message.

### 3. **_Delete schedules_**

`boolean deleteSchedule(String messageID, String channel);`

Method accepts 2 arguments:

> **REQUIRED** `String messageID` -- ID of the message to delete

> **OPTIONAL** `String channel` -- ID/Name of channel where message was scheduled

> **_If "channel" is not null, recurring message will be deleted. Else, normal scheduled message will be deleted._**

Method returns boolean value which is equal to **TRUE** if message is successfully deleted and **FALSE** if deleting failed.

### 4. **_Get list of channels_**

`HashMap<String,String> getChannelsList();`

Method doesn't accept any arguments.

Returns the List of Key-Value pairs of channels, where Key is name of the channel, and Value is ID of channel. Used to display list of channels to user, to enable selecting channel to which to send message.