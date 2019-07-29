## Slack API Implementation provides app users with options to:
* Send public messages
* Send private messages
* Create schedules (messages that will be sent at some point in future)
* Delete schedules
* Create reminders (recurring messages that will be sent at certain time)
* Delete reminders

To use mentioned functions, certain arguments need to be passed:
### 1. **_Public messages_**

`boolean sendMessage(String channel, String text);`

Method accepts 2 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel on which message will be posted

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

Method returns boolean value which is equal to **TRUE** if message is successfully sent and **FALSE** if sending failed.

### 2. **_Private message_**

`boolean sendPrivateMessage(String channel, String text, String user);`

Method accepts 3 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel to which user belongs

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

> **REQUIRED** `String user` -- ID of user who will receive message (only visible to him)

Method returns boolean value which is equal to **TRUE** if message is successfully sent and **FALSE** if sending failed.

### 3. **_Schedule message_**

`String createSchedule(String channel, String text, Date postAt);`

Method accepts 3 arguments:

> **REQUIRED** `String channel` -- ID/Name of channel to which user belongs

> **REQUIRED** `String text` -- Text to send, which will be displayed in message

> **REQUIRED** `Date postAt` -- Date and Time at which message will be send

Method returns ID of scheduled message (as String), which means that message is successfully scheduled and that ID can be used to delete message.