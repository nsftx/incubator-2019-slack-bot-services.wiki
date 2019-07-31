## Slack API Implementation provides app developers with options to:
* Send messages (public and private)
* Create schedules (non-repeating and repeating)
* Delete schedules
* Get the list of channels

Some methods require arguments to be passed in order to use them.

### 1. **_Send messages_**

> PUBLIC MESSAGE

`HashMap<String,String> sendMessage(String channel, String text);`

Method accepts 2 arguments:

> `String channel` - ID/Name of channel on which message will be posted

> `String text` - Text to send, which will be displayed in message

Method returns map of key-value with keys "status" and "message", showing if message was sent successfully, and error details if message failed to send.

> PRIVATE MESSAGE

`HashMap<String,String> sendMessage(String channel, String text, String user);`

Method accepts 3 arguments:

> `String channel` - ID/Name of channel on which message will be posted

> `String text` - Text to send, which will be displayed in message

> `String user` - User to which you want to send message. 

Method returns map of key-value with keys "status" and "message", showing if message was sent successfully, and error details if message failed to send.

### 2. **_Create schedules_**

`String createSchedule(String channel, String text, Date postAt, boolean doRepeat);`

Method accepts 4 arguments:

> `String channel` - ID/Name of channel to which to send message

> `String text` - Text to send, which will be displayed in message

> `Date postAt` - Date and Time at which message will be send

> `boolean doRepeat` - True if message is recurring, False if not.

Method returns ID of scheduled message in text format, which indicates that message is successfully scheduled and that ID can be used to delete message.

### 3. **_Delete schedules_**

`boolean deleteSchedule(String messageID, String channel, boolean wasRepeat);`

Method accepts 3 arguments:

> `String messageID` - ID of the message to delete

> `String channel` - ID/Name of channel where message was scheduled

> `boolean wasRepeat` - TRUE if message was recurring, false if not.

Method returns boolean value which is equal to **TRUE** if message is successfully deleted and **FALSE** if deleting failed.

### 4. **_Get list of channels_**

`List<String> getChannelsList();`

Method doesn't accept any arguments.

Returns the String list of channels (channel names) to enable selecting channel to which to send message.