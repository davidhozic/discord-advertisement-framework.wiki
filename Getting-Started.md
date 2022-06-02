## **Examples**
Because I believe reading documention can be a bit boring, I prepaired some examples in the Examples folder which should show everying you might want to do.<br>
Examples folder: [Examples folder](https://github.com/davidhozic/discord-advertisement-framework/tree/master/Examples)
<br>

## **Getting Started**

This section tells you how to quickly setup everything and begin shilling. <br>

### **Defining the server list**
First you need to import the framework and define the server (GUILD/USER) list.
```py
import framework as fw

servers = [
    ...
]

```
The list should contain [**GUILD**](httpshttps://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild) or/and [**USER**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser) objects. <br>
```py
import framework as fw

servers = [
  fw.GUILD(
    guild_id=snowflake_id_here,
    messages_to_send=[
      fw.TextMESSAGE(...),
      fw.TextMESSAGE(...),
      fw.VoiceMESSAGE(...)
    ],
    generate_log = True
  ),

  fw.USER(
    user_id=snowflake_id_here,
    messages_to_send=[
      fw.DirectMESSAGE(...),
      fw.DirectMESSAGE(...),
      fw.DirectMESSAGE(...)
    ],
    generate_log = True
  )
]
```
**For help with other parameters and more detailed description of what each parameter does,
see [**xxxMESSAGE**](#frameworkxxxmessage) and [**GUILD**](httpshttps://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild), [**USER**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser)**



The list **can also be defined automatically** via the user callback function (see [**run()** function](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun))

```py
import framework as fw

servers = []

async def user_init():
    # Returns the client to send commands to discord, for more info about client see https://docs.pycord.dev/en/master/api.html?highlight=discord%20client#discord.Client
    client = fw.get_client()  
    
    for guild in client.guilds:  # Iterate thru all the guilds where the bot is in
        channels = []
        for i, channel in enumerate(guild.text_channels): # Iterate thru all the text channels in the guild
            if any([x in channel.name for x in allowed_strings]): # Check if any of the strings in allowed_strings are in the channel name
                channels.append(channel.id) # If so, add the channel id to the list
        
        # Add the guild to the internal shilling list
        await fw.core.add_object(   
            fw.GUILD(
                guild.id,                               # Guild id
                [                                       # List of messages
                    fw.TextMESSAGE(None,                    # Start period
                                   5,                       # End period
                                   get_item(a.copy()),      # Data function (can also be just a string, embed or file or a mixture of those in a list)
                                   channels,                # List of channels to send the message to            
                                   "send",                  # Sending moode (send, edit, clear-send)
                                   True                     # Should the message be sent immediately after adding it to the list
                    )                                   
                ],
                True                                    # Should the framework generate a log of sent messages for this guild
            )
        )
```

### **Starting the framework**
After you've defined the server list, all you need to do now is start the framework
by running the [**run()**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun) function and the framework will be shilling.
```py
import framework as fw

servers = []

async def user_init():
    # Returns the client to send commands to discord, for more info about client see https://docs.pycord.dev/en/master/api.html?highlight=discord%20client#discord.Client
    client = fw.get_client()  
    
    for guild in client.guilds:  # Iterate thru all the guilds where the bot is in
        channels = []
        for i, channel in enumerate(guild.text_channels): # Iterate thru all the text channels in the guild
            if any([x in channel.name for x in allowed_strings]): # Check if any of the strings in allowed_strings are in the channel name
                channels.append(channel.id) # If so, add the channel id to the list
        
        # Add the guild to the internal shilling list
        await fw.core.add_object(   
            fw.GUILD(
                guild.id,                               # Guild id
                [                                       # List of messages
                    fw.TextMESSAGE(None,                    # Start period
                                   5,                       # End period
                                   get_item(a.copy()),      # Data function (can also be just a string, embed or file or a mixture of those in a list)
                                   channels,                # List of channels to send the message to            
                                   "send",                  # Sending moode (send, edit, clear-send)
                                   True                     # Should the message be sent immediately after adding it to the list
                    )                                   
                ],
                True                                    # Should the framework generate a log of sent messages for this guild
            )
        )

fw.run(
  token="YOUR_TOKEN_HERE",
  is_user=False,
  server_list=servers,
  user_callback=user_init
)
```
The [**run()**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun) function takes other parameters as well, for more details see [**framework.run()**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun).

### **Obtaining account TOKEN**
To obtain the token for a **BOT** account go to [Discord Developer Portal](https://discord.com/developers/applications), to your application -> bot and copy the token. <br>
To obtain the token for an **USER** account see [YouTube - obtaining user token](https://www.youtube.com/results?search_query=discord+user+account+token). 
If the token is for an **USER** account you also need to set `is_user` to `True` inside the [**framework.run()**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Functions#frameworkrun) function.