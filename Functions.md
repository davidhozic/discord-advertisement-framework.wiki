## framework.**run(...)** 
### **Parameters**
- token             : str       - access token for account
- intents           : discord.Intents - Intents the client should have (gateway events, see https://docs.pycord.dev/en/master/intents.html)
- server_list       : list      - List of [framework.GUILD](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild) objects
- is_user           : bool      - Set to True if token is from an user account and not a bot account
- user_callback     : function  - User callback async function (gets called after framework is ran, but before initialization of any objects)
- server_log_output : str       - Path where the server log files will be created (in case SQL logging is not used)
- sql_manager       : [LoggerSQL](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkloggersql) - SQL controller object used to save logs into the database
- debug             : bool      - Print trace message to the console,
                                  usefull for debugging if you feel like something is not working
```py
framework.run(  token="your_token_here",                # MANDATORY
                server_list = [framework.GUILD(...),    # OPTIONAL (if not provided, the objects need to be added via add_object function)
                                framework.GUILD(...)],
                is_user=False,                          # OPTIONAL
                user_callback=None,                     # OPTIONAL
                server_log_output="History"             # OPTIONAL
                sql_manager=framework.LoggerSQL(...),   # OPTIONAL
                intents=discord.Intents.default(),      # OPTIONAL
                debug=True)                             # OPTIONAL
```


## framework.**get_client()**

### **Description**
The framework.**get_client** returns an object which is used to interact with Discord using their API. <br>
You can call this function to get the internal Client object instead of making a new Client objects.<br>
See more here: **[discord.Client](https://docs.pycord.dev/en/master/api.html?highlight=client#discord.Client)**.



## framework.**shutdown()**
### **Description**
The framework.**shutdown()** functions accepts no parameters and returns None.<br>
It is used to fully shutdown the framework and then **exit** out of the program.<br>



## framework.**add_object**
### **Description**
Takes either [xxxMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkxxxmessage), [GUILD](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild) or [USER](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser) and adds it into the framework.
If the object is [xxxMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkxxxmessage), it also accepts the guild_id parameter and then it adds the message into the GUILD/USER object that matches the guild_id.
If the object is [GUILD](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkguild) or [USER](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkuser), then the object is added into the shilling list.

### **Return**
Returns True on success, False on failure
```py
@overload
async def add_object(obj: guild.BaseGUILD) -> bool: 
    """
    Name:   add_object
    Params: obj ~ guild to add to the framework
    Return: bool
    Info:   Adds an GUILD/USER to the framework"""
    ...

@overload
async def add_object(obj: message.BaseMESSAGE, guild_id: int) -> bool:
    """
    Name:   add_object
    Params: obj ~ message to add to the framework
            guild_id ~ guild id of the guild to add the message to
    Return: bool
    Info:   Adds a MESSAGE to the framework"""    
    ...
```
<br>

## framework.**remove_object**
### Description
It accepts either **guild_id**, in that case it will remove the guild object that matches  the guild_id from the shilling list,
or a **iterable (list) of integers**, in that case it will remove the MESSAGE objects that contain all of the channels in the iterable (data) passed to the remove_object function.

### Return
Returns True on success or False on failure.
```py
@overload
def remove_object(data: int) -> bool: 
    """
    Name:   remove_object
    Params: guild_id ~ id of the guild to remove
    Return: None
    Info:   Removes a guild from the framework that has the given guild_id"""
    ...

@overload
def remove_object(data: Iterable) -> bool:
    """
    Name:   remove_object
    Params: channel_ids ~ set of channel ids to look for in the message 
    Return: bool
    Info:   Remove messages that contain any of the channel ids in the set"""
    ...
```