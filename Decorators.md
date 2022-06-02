**Inside the framework**, there is only one decorator:

## framework.**data_function**

- This decorator accepts a function as it's parameter and then returns a object that will be called by the framework. To use an **user defined function as parameter** to the [framework.TextMESSAGE/framework.VoiceMESSAGE/DirectMESSAGE](https://github.com/davidhozic/discord-advertisement-framework/wiki/Classes-(Objects)#frameworkxxxmessage) data parameter, you **MUST** use this decorator beforehand. Please see the **Examples** folder.
- Usage:
    ```py
    import datetime
    import framework as fw
    
    ####################################################################################################
    @fw.data_function # <---- VERY IMPORTANT! If you don't do this, the function will only be called when you pass it to the data parameter
    def some_function(parameter1, parameter2):
        l_dt = datetime.datetime.now()
        return f"Good day! It is {l_dt.day}.{l_dt.month}.{l_dt.year}  {l_dt.hour}:{l_dt.minute}"
    
    @fw.data_function
    def some_other_function():
        audio_list  = ["Rickroll.mp3", "Careless_Whisper.mp3", ...]
        return fw.AUDIO( audio_list.pop(random.randrange(0, len(audio_list))) ) 
    ####################################################################################################
    
    servers = [
        fw.GUILD(
            guild_id=123456,
            messages_to_send=[
                fw.TextMESSAGE(
                            start_period=None,
                            end_period=1 * fw.C_DAY_TO_SECOND,
                            data=some_function(1234, 5678),
                            channel_ids= [21345, 23132, 2313223],
                            mode="send",
                            start_now=True
                            ),
                fw.VoiceMESSAGE(
                            start_period=None,
                            end_period=60,
                            data=some_other_function(),
                            channel_ids= [21345, 23132],
                            start_now=True
                            )
            ],
            generate_log=True
        ),
        fw.USER(
            user_id=123456789,
            messages_to_send=[
                fw.DirectMESSAGE(
                            start_period=None,
                            end_period=15,
    
                            data=["Hello World",
                                    l_file1,
                                    l_file2,
                                    l_embed],
                            mode="send",
                            start_now=True
                            ),  
                    ],
                    generate_log=True
                )
    ]
    
    ...
    ```