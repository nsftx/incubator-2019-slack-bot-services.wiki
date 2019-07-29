## Slack API Implementation provides app users with options to:
* Send public messages
* Send private messages
* Create schedules (messages that will be sent at some point in future)
* Delete schedules
* Create reminders (recurring messages that will be sent at certain time)
* Delete reminders

To use mentioned functions, certain arguments need to be passed:
1. **_Public messages_**

`boolean sendMessage(String channel, String text);`