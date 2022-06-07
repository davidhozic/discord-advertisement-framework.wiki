The framework allows to log sent messages for each GUILD/USER (if you set the "generate_log" to True inside the [**[GUILD](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild) or [**[USER](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser) object).
There are 2 different types of logs:

- [[Relational database logs (MSSQL)](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#relational-database-log)](#relational-database-log)

- [[JSON file logs](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#json-file-log)](#json-file-log)

  

# **Relational Database Log**

This type of logging enables saving logs to a remote server inside the database. Currently **only Microsoft SQL server is supported.**<br>
In addition to being smaller in size, they are also easier to manage and view and proccess.

## **Usage**

To use a SQL base for logging, you need to pass the [**[run()](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun) function with the
sql_manager parameter and pass it the [**[LoggerSQL](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkloggersql)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkloggersql) object.

```py
  import framework as fw
  
  ...

  fw.run(
    ...,
    sql_manager=fw.LoggerSQL("username", "password", "server_ip_url", "database_name")
  )
```

## **Features**

- Automatic creation of tables, procedures, functions, views, triggers
- Caching for faster logging
- Low redundancy for reduced file size
- Automatic error recovery:
  - Automatic reconnect on disconnect ~ Retries 3 times in delays of 5 minutes, then switches to file logging
  - If tables are deleted, they are automatically recreated
  - If cached values get corrupted, they are automatically recached
  - If there are other unhandable errors, the framework switches to file logging

**\*NOTE:** The database must already exist! However it can be completly empty, no need to manually create the schema.

## **ER diagram of the logs**

![ER SQL diagram](https://github.com/davidhozic/discord-advertisement-framework/blob/master/documentation_src/er_diagram.png)

## **Tables**:

*(If the attribute is bold, it means it is a primary key).*

- MessageLOG: <a id="dbmessagelog"></a><br>
  This table contains the actual logs of sent messages, if the message type is **DirectMESSAGE**, then all the information is stored in this table.
  If the types are **Voice/Text**MESSAGE, then part of the log (to which channels it sent), is saved in the [**[MessageChannelLOG](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbmessagechannellog)**](#dbmessagechannellog) table.

  Attributes:

  - **id**: int ~ This is an internal identificator of the log inside the database.
  - sent_data: int ~ Foreign key pointing to a row inside the [**[DataHISTORY](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbdatahistory)**](#dbdatahistory) table.
  - message_type: int ~ Foreign key identificator pointing to a entry inside the [**[MessageTYPE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbmessagetype)**](#dbmessagetype) table.
  - guild_id: int ~ (Internal id) Foreign key pointing to [**[GuildUSER](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbguilduser)**](#dbguilduser) table
  - message_mode: int ~ Foreign key pointing to [**[MessageMODE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbmessagemode)**](#dbmessagemode) table. This is non-null only for [**[DirectMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkdirectmessage)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkdirectmessage) and [**[TextMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage)
  - dm_success: bit ~ Only for [**[DirectMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkdirectmessage)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkdirectmessage). This is set to 1 if the sent attempt was **successful** or 0 if the sent attempt was **unsuccessful**
  - dM_reason: str ~  This not null only if **dm_success** is set to 0, in that case it contains the string representation of the error that caused the message send attempt to be unsuccessful.
  - timestamp: datetime ~ The timestamp of the message send attempt.

  <br>

- DataHISTORY: <a id="dbdatahistory"></a> <br>
  This table contains all the **different** data that was ever advertised. Every element is **unique** and is not replicated.
  This table exist to reduce reduncancy and file size of the logs whenever same data is advertised multiple times.
  When a log is created, it is first checked if the data sent was already sent before, if it was the id to the existing DataHISTORY row is used,
  else a new row is created.

  Attributes:

  - **id**: int ~ Internal identificator of data inside the database.
  - content: str ~ Actual data that was sent.

  <br>

- MessageTYPE: <a id="dbmessagetype"></a> <br>
  This is a lookup table containing the the different message types that exist within the framework (xMESSAGE).

  Attributes:

  - **id**: int ~ Internal identificator of the message type inside the database.
  - name: str ~ The name of the actual message type.

  <br>

- GuildUSER: <a id="dbguilduser"></a> <br>
  The table contains all the guilds/users the framework ever generated a log for.

  Attributes:

  - **id**: int ~ Internal identificator of the Guild/User inside the database.
  - snowflake_id: int ~ The discord (snowflake) identificator of the User/Guild
  - name: str ~ Name of the Guild/User
  - guild_type: int ~ Foreign key pointing to [**[GuildTYPE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbguildtype)**](#dbguildtype) table.

  <br>

- MessageMODE: <a id="dbmessagemode"></a> <br>
  This is a lookup table containing the the different message modes available by **Text/Direct**MESSAGE, it is set to null for **Voice**MESSAGE.

  Attributes:

  - **id**: int ~ Internal identifier of the message mode inside the database.
  - name: str ~ The name of the actual message mode.

  <br>

- GuildTYPE: <a id="dbguildtype"></a> <br>
  This is a lookup table containing types of the guilds inside the framework (xGUILD).

  Attributes:

  - **id**: int ~  Internal identifier of the guild type inside the database.
  - name: str ~ The name of the guild type.

  <br>

- CHANNEL: <a id="dbchannel"></a> <br>
  The table contains all the channels that the framework ever advertised into.

  Attributes:

  - **id**: int ~ Internal identifier of the channel inside the database
  - snowflake_id: int ~ The discord (snowflake) identifier representing specific channel
  - name: str ~ The name of the channel
  - guild_id: int ~ Foreign key pointing to a row inside the [[GuildUSER](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbguilduser)](#dbguilduser) table. It points to a guild that the channel is part of.

  <br>

- MessageChannelLOG: <a id="dbmessagechannellog"></a> <br>
  Since messages can send into multiple channels, each MessageLOG has multiple channels which
  cannot be stored inside the [**[MessageLOG](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbmessagelog)**](#dbmessagelog).
  This is why this table exists. It contains channels of each [**[MessageLOG](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbmessagelog)**](#dbmessagelog).

  Attributes:

  - **log_id**: int ~ Foreign key pointing to a row inside [**[MessageLOG](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbmessagelog)**](#dbmessagelog) (to which log this channel log belongs to).

  - **channel_id**  ~ Foreign key pointing to a row inside the [**[CHANNEL](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging/_edit#dbchannel)**](#dbchannel) table.

    


# **JSON File Log**

The logs are written in the JSON format and saved into a JSON file, that has the name of the guild or an user you were sending messages into.
The JSON files are fragmented by day and stored into folder "Year/Month/Day", this means that each day a new JSON file will be generated for that specific day for easier managing,
for example, if today is 13.07.2022, the log will be saved into the file that is located in 

```
History
└───2022
│   └───07
│       └───13
|           └─── #David's dungeon.json
```

The logs are saved in the following format (JSON keys):

- name  -- The display name of the guild or an user
- id    -- The discord's snowflake ID of the guild or the user
- type  -- The type of object that created this log ([[GUILD](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild)](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild) or [[USER](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser)](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser))
- message_history   -- A list of all the message logs, this is dependent on the type of [**[xxxMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkxxxmessage)**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkxxxmessage):
  - for **TextMESSAGE**:
    - sent_data -- contains the information about the sent data, can contain (the following keys are only present if that type of data was sent):
      - sent_text -- the text that was sent
      - sent_embed -- The embed that was sent, can contain the following (it only contains certain item if it was specified in the embed):
        - title
        - author
        - thumbnail
        - image
        - description
        - color
        - fields -- list of the embedded fields, each field contains:
          - inline -- bool variable that specifies if the field was inline with the prev. or next field
          - name   -- name of the field
          - content -- text inside the field body
      - sent_files -- List of paths to the sent files
    - channels -- dictionary of channels, contains:
      - successful -- list of channels that the message was successfuly sent to, contains:
        - name
        - id
      - failed  -- list of channels that the message failed to be sent to, contains:
        - name
        - id
        - reason
    - type  -- This is always TextMESSAGE
    - mode  -- The sending mode ("send", "edit", "clear-send")
    - index -- Index of the log, new items are added to the top of the list
    - timestamp -- The timestamp of the message

  - for **VoiceMESSAGE**:
    - streamed_audio -- The audio file that was streamed to the channels
    - channels -- dictionary of channels, contains:
      - successful -- list of channels that the message was successfuly sent to, contains:
        - name
        - id
      - failed  -- list of channels that the message failed to be sent to, contains:
        - name
        - id
        - reason
    - type  -- This is always VoiceMESSAGE
    - index -- Index of the log, new items are added to the top of the list
    - timestamp -- The timestamp of the message

  - for **DirectMESSAGE**:
    - sent_data -- contains the information about the sent data, can contain (the following keys are only present if that type of data was sent):
      - This is exactly the same as in **TextMESSAGE**
    - success_info -- dictionary containing:
      - success -- bool variable that signals that sending was successful
      - reason -- [only present if success is false] The reason why sending failed
    - type  -- This is always DirectMESSAGE
    - mode  -- The sending mode ("send", "edit", "clear-send")
    - index -- Index of the log, new items are added to the top of the list
    - timestamp -- The timestamp of the message

## **Example**

```json
{
    "name": "\\David's dungeon",
    "id": 863071397207212052,
    "type": "GUILD",
    "message_history": [
        {
            "sent_data": {
                "text": "First message"
            },
            "channels": {
                "successful": [
                    {
                        "name": "spam",
                        "id": 964251195168423999
                    }
                ],
                "failed": []
            },
            "type": "TextMESSAGE",
            "mode": "send",
            "index": 0,
            "timestamp": "18.04.2022 13:06:57"
        }
    ]
}
```