This framework uses [**PYCORD**](https://docs.pycord.dev/en/master/) to function, which is a discord API wrapper written in python. <br>
Because of this it is very easy to use PyCord along side the framework.<br>
All you need to do to use PyCord is import the library from the framework and if you want to use the started client, call the framework.get_client() function

```py
import framework as fw
from framework import discord

async def main():
  embed = discord.Embed()  # Directly from Pycord 
  client = fw.get_client()  # Gets the client object
  for guild in client.guilds:
    for channel in guild.channels:
        print(channel.name)

fw.run(
  token="JSMXqAHWQHRnSHQHJNFMQIHGQHJWDASH134SJDHS2", # Example account token
  server_list=[...],
  user_callback=main
)