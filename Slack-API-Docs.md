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

> Method accepts 2 arguments:

> `String channel` -- **REQUIRED** ID/Name of channel on which message will be posted\n
> `String text` -- **REQUIRED** Text to send, which will be displayed in message

> Method returns boolean value which is equal to **TRUE** if message is successfully sent and **FALSE** if sending failed.

### 2. **_Private message_**

`boolean sendPrivateMessage(String channel, String text, String user);`

> Method accepts 3 arguments: