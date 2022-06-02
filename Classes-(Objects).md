## framework.**LoggerSQL**

This class is used to create the SQL manager objects in case you want to use SQL based logging instead of file logging.
It is used as the *sql_manager* argument to the [framework.**run()**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun) function.<br>

**\*NOTE:** The database must already exist! However it can be completely empty, no need to manually create the schema.

For more details see [**Logging**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging).

### **Parameters**

- username: str   - username to login with
- password: str   - password to login with
- server IP/URL: str - IP address or URL to the server
- database: str - Name of the database

```py
fw.run(...,
       sql_manager=fw.LoggerSQL("david", "cooldude", "mysupersecretserver.com", "my_database"),
       ...)
```


## framework.**EMBED**

| **NOTE**                                                     |
| ------------------------------------------------------------ |
| This is only available to use if running on a **bot account**. |

The **EMBED** class is an inherited class from discord.Embed meaning it has the same methods as [discord.Embed](https://docs.pycord.dev/en/master/api.html?highlight=discord%20embed#discord.Embed) but you can create a full embed without actually having to call those methods. 

### **Parameters**

- Inherited from discord.Embed:
  - For original parameters see [discord.Embed](https://docs.pycord.dev/en/master/api.html?highlight=discord%20embed#discord.Embed)

- Additional:
  - Author name (author_name) - Name of the author
  - Author icon (author_icon) - URL to author's icon
  - Author image(image)       - URL to an image (placed at the bottom)
  - Thumbnail (thumbnail)     - URL for a thumbnail (placed top right)
  - Fields (fields)           - list of [EmbedFIELD](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkembedfield) objects   

### **Methods**

  - ```py
    EMBED.from_discord_embed(
                                _object: discord.Embed
                            )
    ```

      - **Info:** The method converts a **discord.Embed** object into a **framework.EMBED object**
      - **Parameters** 
        - _object : discord.Embed = object to convert
          <br>

## framework.**EmbedFIELD**

| **NOTE**                                                     |
| ------------------------------------------------------------ |
| This is only available to use if running on a **bot account**. |

The **EmbedFIELD** is used with combination of [framework.**EMBED**:](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkembed) as one of it's parameters that represents one of the fields inside the embedded message.

### **Parameters**

- Field name (name)         : str  -  Name of the field
- Field content (content)   : str  -  Text that is placed inside the embedded field
- Inline (inline)           : bool -  If True and the previous or next embed field also have inline set to true, it will place this field in the same line as the previous or next field
  <br>

## framework.**FILE**

The **FILE** objects represents a file you want to send to discord. 

### **Parameters**

- File name (filename)  - path to the file you want to send to discord
  <br>

## framework.**AUDIO**

The **AUDIO** parameter represents an audio stream, you want streamed into a voice channel.

### **Parameters**

- File name (filename)  - path to the audio file you want to stream to discord

  

## framework.**GUILD**

The **GUILD** object represents a server to which messages will be sent.

### **Parameters**

- **guild_id** - identificator which can be obtain by enabling [developer mode](https://techswift.org/2020/09/17/how-to-enable-developer-mode-in-discord/) in discord's settings and afterwards right-clicking on the server/guild icon in the server list and clicking **"Copy ID"**,
- **messages_to_send** - List of [**TextMESSAGE**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage) and/or [**VoiceMESSAGE**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkvoicemessage)  objects
- **generate_log** - bool variable, if True it will generate a file log for each message send attempt.

```py
framework.GUILD(

        guild_id=123456789,         ## ID of server (guild)
        messages_to_send=[          ## List xxxMESSAGE objects 
            framework.TextMESSAGE(...),  
            framework.VoiceMESSAGE(...),  
            framework.TextMESSAGE(...),  
            framework.VoiceMESSAGE(...),
            ...
        ],
        generate_log=True           ## Generate file log of sent messages (and failed attempts) for this server 
        )
```



## framework.**USER**

The **USER** object represents a user to which **direct messages** will be sent.

### **Parameters**

- **user_id** - identificator which can be obtain by enabling [developer mode](https://techswift.org/2020/09/17/how-to-enable-developer-mode-in-discord/) in discord's settings and afterwards right-clicking on the server/guild icon in the server list and clicking **"Copy ID"**,
- **messages_to_send** - List of [**DirectMESSAGE**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkdirectmessage) objects
- **generate_log** - bool variable, if True it will generate a file log for each message send attempt.

### **Example**

```py
framework.USER(

        user_id=123456789,                  ## ID of the user 
        messages_to_send=[                  ## List DirectMESSAGE objects 
            framework.DirectMESSAGE(...),
            framework.DirectMESSAGE(...),
            ...
        ],
        generate_log=True                   ## Generate file log of sent messages (and failed attempts) for this server 
        )
```



## framework.**xxxMESSAGE**

### **xxxMESSAGE types**

The framework has 3 types of MESSAGE objects:

- [**Text**MESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage)
- [**Direct**MESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkdirectmessage)
- [**Voice**MESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkvoicemessage)

, where the **Text**MESSAGE and **Direct**MESSAGE are very simillar with the difference being **Direct**MESSAGE is for direct messages (DMs).

### **Common parameters**

Since all the classes inherit the **Base**MESSAGE class, they share certain parameters:

- **start_period** and **end_period**: `int` - The parameters specify the period on which framework will
  try to send messages and also (if you are using the [data_function](https://github.com/davidhozic/discord-advertisement-framework/wiki/Decorators#frameworkdata_function)), the period on which your data function wil be called.
    - **start_period** can be one of the 2:
      - **Integer >= 0**: the period will be randomly choosen between **start_period** and **end_period**, and it is randomized after each send attempt.
      - **None**: The sending period will be equal to the **end_period**

- data: `message type dependant` - The data parameter describes the data that will be sent to Discord, <br>
  this is more detailly defined in the inherited classes.
- start_now: `bool` - This parameter dictates if the message should be sent as soon as the framework is ran or wait the period first.

## framework.**TextMESSAGE**

The **Text**MESSAGE class represents a message that will be sent into **text channels**.

### **Parameters**

Additionally to the [common parameters](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#common-parameters) the **Text**MESSAGE accepts the following parameters:

- **data** - The data parameter is the actual data that will be sent using discord's API. The **data types** of this parameter can be: 

  - **str** (normal text),

  - [framework.**EMBED**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkembed),

  - [framework.**FILE**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkfile),

  - **list/tuple** containing the above listed types (maximum 1 str, 1 embed and up to 10 files)

  - **Function** defined by the user:
    <a id=text_msg_param_function></a>

    - Parameters: The function is allowed to accept anything

    - Return: The function **must** return any of the **above data types** or the **None** object if no data is ready to be sent.<br>
      If **None** is returned by the function, the framework will skip the send attempt and retry after it's **configured period**. For example you could make the framework call your function on more regular intervals and then decide within the function if anything is to be returned and if nothing is to be returned, you would return None.

    - **IMPORANT:** if you decide to use an user defined function as the data parameter, you **MUST** use the [framework.**data_function**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Decorators#frameworkdata_function) decorator on it.
      When you pass the function to the data parameter, pass it in the next format:

      | **NOTE 1**:                                                  |
      | ------------------------------------------------------------ |
      | When you use the framework.data_function decorator on the function, it returns a special class that is used by the framework to get data,<br> so consider making another function with the same definition and a different name or consider making this function to retreive data only.<br> Because the decorator returns a class and assigns it to the function name, you can no longer use this function as a regular function, |

      | **NOTE 2**:                                                  |
      | ------------------------------------------------------------ |
      | If you don't use the **framework.data_function** decorator, the function will only get called once(when you pass it to the data) and will not be called by the framework dynamically. |

    - Usage:

      ```py
      @framework.data_function # <- IMPORTANT!!!
      def function_name(parameter_1, parameter_2):
          """
          Info: Function returns a different string each time when called by the framework making the sent data dynamic.
          """
          return f"Parameter: {parameter_1}\nTimestamp: {datetime.datetime.now()}"
      
      framework.TextMESSAGE(...,
                      data=function_name(parameter_1, parameter_2),
                      ...)    
      ```

- **channel_ids** - List of IDs of all the channels you want data to be sent into.

- **mode**   - string variable that defines the way message will be sent to a channel.<br>
  This parameter can be:

  - "send"  - Each period a new message will be sent to a channel,
  - "edit"  - The previous message will be edited or a new sent if it doesn't exist,
  - "clear-send" - Previous message sent to a channel will be deleted and then a new message will be sent.<br>

### **Example**

```py
framework.TextMESSAGE(
                start_period=None,              # If None, messages will be send on a fixed period (end period)
                end_period=15,                  # If start_period is None, it dictates the fixed sending period,
                                                # If start period is defined, it dictates the maximum limit of randomized period
                data= ["Some Text",
                       framework.EMBED(...),
                       framework.FILE("file.txt")    ],               # Data yo you want sent to the function (Can be of types : str, embed, file, list of types to the left
                                                # or function that returns any of above types(or returns None if you don't have any data to send yet), 
                                                # where if you pass a function you need to use the framework.data_function decorator on top of it ).
                channel_ids=[123456789],        # List of ids of all the channels you want this message to be sent into
                mode="send",                    # New message will be sent each period (can also be "edit" to edit previous message in channel or "clear-send" to delete old message and then send a new message)
                start_now=True                  # Start sending now (True) or wait until period
                ),  
```

<br>

## framework.**DirectMESSAGE**

The **Direct**MESSAGE represents a message that is sent into direct messages of an user. It used with USER class as the **messages_to_send** parameter.<br>
Apart from being sent into direct messages it is very simillar to the [framework.**TextMESSAGE**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage).

### **Parameters**

Additionally to the [common parameters](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#common-parameters) the **Direct**MESSAGE accepts the following parameters:

- data - This is exactly the same as the data parameter for the [**Text**MESSAGE parameters](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage), please refer to it's parameters section.
- mode - This is exactly the same as the data parameter for the [**Text**MESSAGE parameters](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworktextmessage), please refer to it's parameters section.

### **Example**

```py
framework.USER(
        user_id=123456789,                                  # ID of server (guild)
        messages_to_send=[                                  # List MESSAGE objects
            framework.DirectMESSAGE(
                                    start_period=None,      # If None, messages will be send on a fixed period (end period)
                                    end_period=15,          # If start_period is None, it dictates the fixed sending period,
                                                            # If start period is defined, it dictates the maximum limit of randomized period
                                    data=["Hello World",    # Data you want to sent to the function (Can be of types : str, embed, file, list of types to the left
                                        l_file1,            # or function that returns any of above types(or returns None if you don't have any data to send yet),
                                        l_file2,            # where if you pass a function you need to use the framework.FUNCTION decorator on top of it ).
                                        l_embed],           
                                    mode="send",            # "send" will send a new message every time, "edit" will edit the previous message, "clear-send" will delete
                                                            # the previous message and then send a new one
                                    start_now=True          # Start sending now (True) or wait until period
                                   ),  
        ],
        generate_log=True                                   ## Generate file log of sent messages (and failed attempts) for this user <br>
```



## framework.**VoiceMESSAGE**

The **Voice**MESSAGE represents a message that will be **streamed** into an audio channel.

| **NOTE 1**                                                   |
| ------------------------------------------------------------ |
| **VoiceMESSAGE** requires  [**FFMPEG**](https://www.ffmpeg.org/) installed and added to **PATH** to work. |

| **NOTE 2**                                                   |
| ------------------------------------------------------------ |
| The period for VoiceMESSAGE dictates the period of CONNECTING. |
| If your period is 10 second and your audio file is 5 seconds long, then the between messages will be 5 seconds and time between connecting to VC will be 10 seconds |

### **Parameters**

Additionally to the [common parameters](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#common-parameters) the **Voice**MESSAGE accepts the following parameters:

- **channel_ids** - List of IDs of all the channels you want data to be sent into.
- data - this parameter represents the data that is actually send to Discord. It can be:
  - [framework.**AUDIO**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkaudio) - This class represents an audio file that is going to be streamed.
  - **list** containing one audio file, if more are given, only the last is considered. This is allowed only for analogity with the TextMESSAGE and DirectMESSAGE data parameters.
  - **Function** defined by the user:
    - Return: The function **must** return any of the **above data types** or the **None** object if no data is ready to be sent.<br>
    - Other rules here are the same as in [framework.**TextMESSAGE** function parameter](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#text_msg_param_function)

### **Example**

```py
framework.VoiceMESSAGE(
                start_period=None,                          # If None, messages will be send on a fixed period (end period)
                end_period=15,                              # If start_period is None, it dictates the fixed streaming period (period of channel join).,
                data=[framework.AUDIO("rick.mp3")],         # Data you want to send (Can be of types : AUDIO or function that returns any of above types [or returns None if you don't have any data to send yet])
                    
                channel_ids=[12345],
                start_now=True
            )
```