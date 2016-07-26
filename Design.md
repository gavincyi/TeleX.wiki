## Introduction

This page covers the architecture of the bot. For developers who would like to customize the current bot or contributes to the current project, I highly recommend you to go through this page

## Terminology
A few terms will be used frequency in the passage. Before digging into the design, I hope we will consent the definitions.

* Source/Target ID - In every conversation, each user is assigned with an ID. The ID is public and a user can contain more than one ID (as he has a few conversation channel). 
* Channel - One side of a conversation. "Telegram channel" will be explicitly stated out when necessary. 
* Requester - User who sends out the query
* Respondent - User who responses the query

## Action

### Query
When an user sends out an query, the query is then broadcasted to the specified Telegram channel. A source ID is assisted to the query. If the user wants to close the query, i.e. not to received any unsolicited response for the query, he takes the source ID to unmatch it.

### Response
When an user (respondent) sees a query in the Telegram channel and plans to reply it, he responses with the query ID (target ID) to the bot. When the response is sent out, he is then assigned with a new ID.

The requester replies with the respondent's source ID , while the respondent with the requester's query ID. If either of them close the conversation, they are not longer able to send the response to each other.

### Match
When requester and respondent both agrees to match, the contact is then exchanged. When one of them has clicked to match, his contact is archived until both agree to reveal the identities. The contacts are sent out once only.

### Unmatch
When requester would like to close the query, i.e. refuse to receive responses anymore afterward, he then unmatches the query ID.

When either requestor or respondent close a conversation, both cannot send out responses to the channel.

## Database

A few actions are currently supported for user interaction. For each command sent to the bot, the bot either writes or reads from the database, or does the both. The table structure and its functionality will be briefly discussed here. The fields followed with asterisk are the component of a key.

### User states
State machine model is employed for tracing the users' action. Users sending out plain text (rather than command) during queuing is completely distinct from that in start up. The table "user_states" keep track of the latest user action.

|Field|Type|Description|
|:---:|:--:|:---------:|
|chatid*|String|Telegram chat ID.|
|state|Int|Current state.|
|prevstate|Int|Previous state.|
|transit|Int|The transition from prevstate to state.|
|lasttargetid|Int|Last target ID.|
|lastmsgid|Int|Last message ID.|

It is the only table assumed to be written without race condition. The user sends out command and gets back the solicited response. No multi-threading or asynchronized process on a single user.

### Channels
A channel can be a query or a one-side communication.

|Field|Type|Description|
|:---:|:--:|:---------:|
|channelid*|Int|Channel ID|
|sourceid|Int|Source ID. The sender public ID.|
|sourcechatid**|String|Source chat ID. The sender Telegram chat ID.|
|targetid**|Int|Target ID. The recipient public ID.|
|targetchatid|String|Source chat ID. The recipient Telegram chat ID.|
|public|Int|Indicates a query if the value is 1. A response otherwise.|
|live|Int|Indicates the channel is alive if the value is 1.|
|match|Int|Indicates the channel is matched if the value is 1.|

For query, the field "public" is always 1, field "sourceid" and "sourcechatid" are undefined, and field "targetid" is the query ID. For example, to select the channel of query ID 1234, the following SQL command should be run

```
select * from channels where targetid=1234 and sourcechatid=''
```

If a successful response is created, two channels are created correspondingly. One is for the requester while another is for the respondent. For example, to get the channel for a respondent with Telegram chat ID 123456, to a requester of target ID 59, the following SQL command should be run

```
select * from channels where targetid=59 and sourcechatid='123456'
```

If the channel is not live anymore, responses cannot be forwarded to both of them, or the query is no longer allowing response (but its corresponding active conversations persist). 

If the both channels carry a match value of 1, contacts will be exchanged.

### Messages
All query and response messages are stored under the table.

|Field|Type|Description|
|:---:|:--:|:---------:|
|msgid*|Int|Message ID|
|channelid|Int|Channel ID|
|sourceid|Int|Sender public ID|
|sourcechatid|String|Sender Telegram chat ID|
|msg|String|The query or response|

### Contacts
When an user agrees to match, his contact is stored in the table for exchanging contacts in the future.

|Field|Type|Description|
|:---:|:--:|:---------:|
|chatid*|String|Telegram chat ID|
|phonenumber|String|User phone number|
|firstname|String|User first name|
|lastname|String|User last name|
