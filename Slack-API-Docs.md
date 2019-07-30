## Slack API Implementation provides app users with options to:
* Send messages (public and private)
* Create schedules (non-repeating and repeating)
* Delete schedules

To use mentioned functions, certain arguments need to be passed:

### FOR OPTIONAL ARGUMENTS - PASS "null" IF ARGUMENT NOT NEEDED!

### 1. **_Send messages_**

`boolean sendMessage(String channel, String text, String user);`

Method accepts 3 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel on which message will be posted

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

> **OPTIONAL** `String user` -- User to which you want to send message. 

> _**If "user" argument is empty, public message will be sent. Else, private message to that user will be sent.**_

Method returns boolean value which is equal to **TRUE** if message is successfully sent and **FALSE** if sending failed.

### 3. **_Create schedules_**

`String createSchedule(String channel, String text, Date postAt, boolean doRepeat, String user);`

Method accepts 5 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel to which user belongs

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

> **REQUIRED** `Date postAt` -- Date and Time at which message will be send

> **REQUIRED** `boolean doRepeat` -- True if message is recurring, False if not.

> **OPTIONAL** `String user` -- User for which to set recurring message. 

> _**"User" argument is used only for recurring messages. If "doRepeat" is set to true, and user is not null, then recurring message will be set for that user. Else if user is null, then recurring message will be set for user that set recurring message.**_

Method returns ID of scheduled message (as String), which means that message is successfully scheduled and that ID can be used to delete message.