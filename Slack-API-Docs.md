## Slack API Implementation provides app developers with options to:
* Send messages (public, private, poll)
* Create schedules (non-repeating and repeating)
* Delete schedules
* Get the list of channels

Some methods require arguments to be passed in order to use them.

### 1. **_Send messages_**

> _**PUBLIC MESSAGE**_

`boolean sendMessage(String channel, String text, boolean isSmallImage);`

Method accepts 2 arguments + 1 optional:

> `String channel` - ID/Name of channel on which message will be posted,

> `String text` - Text of the message being send.

> _OPTIONAL_ `boolean isSmallImage` - Boolean to indicate which type of image to send, true - small image | false - large image. DEFAULT - FALSE.

Method returns boolean value TRUE if message is sent successfully. ELSE, it throws exception.

> _**PRIVATE MESSAGE**_

`boolean sendMessage(String channel, String text, String user, boolean isSmallImage);`

Method accepts 3 arguments + 1 optional:

> `String channel` - ID/Name of channel on which message will be posted,

> `String text` - Text of the message being send,

> `String user` - User to whom message will be sent.

> _OPTIONAL_ `boolean isSmallImage` - Boolean to indicate which type of image to send, true - small image | false - large image. DEFAULT - FALSE.

Method returns boolean value TRUE if message is sent successfully. ELSE, it throws exception.

> _**POLL MESSAGE**_

`boolean sendMessagePoll(String channel, String text, List<String> voteOptions, UUID pollID);`

Method accepts 4 arguments:

> `String channel` - ID/Name of channel on which poll will be posted,

> `String text` - Text of the poll being send,

> `List<String> voteOptions` - List of available options for voting,

> `UUID pollID` - Unique ID of poll to create, used to map votes with right poll, and differentiate polls from each other.

Method returns TRUE if poll is sent successfully. ELSE, it throws exception.

### 2. **_Create schedules_**

> _**NON-REPEATING SCHEDULES**_

`String createSchedule(String channel, String text, Date postAt);`

Method accepts 3 arguments:

> `String channel` - ID/Name of channel to which to schedule message,

> `String text` - Text of the message being scheduled,

> `Date postAt` - Date and Time at which message will be posted.

Method returns ID of the scheduled message if message was scheduled successfully. ELSE, it throws exception.

> _**REPEATING SCHEDULES**_

`String createSchedule(String channel, String text, Date postAt, String repeatInterval);`

Method accepts 4 arguments:

> `String channel` - ID/Name of channel to which to schedule message,

> `String text` - Text of the message being scheduled,

> `Date postAt` - Date and Time at which message will be posted,

> `String repeatInterval` - Text indicating the interval of recurring schedule. At the moment, only "WEEKLY" is supported.

Method returns all scheduled messages IDs in one String if message was scheduled successfully. ELSE, it throws exception.

### 3. **_Delete schedules_**

`boolean deleteSchedule(String scheduleID, String channel);`

Method accepts 2 arguments:

> `String scheduleID` - ID of the schedule user wants to delete,

> `String channel` - ID/Name of channel where message was scheduled.

Method returns TRUE if schedule is deleted successfully. ELSE, it throws exception.

### 4. **_Get list of channels_**

`List<Channel> getChannelsList();`

Method doesn't accept any arguments.

Method returns a list of Channel objects with name and id of each channel.