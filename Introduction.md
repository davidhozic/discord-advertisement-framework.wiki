Welcome to the Discord Advertisement Framework.<br>
The framework is a small framework that allows you to easily write your own **shilling**/advertisement application.

## Key Features

- Advertisement to multiple guilds/users

- Direct messages (user), voice channels(guild), text channels(guild)

- Message attempt [logging](https://github.com/davidhozic/discord-advertisement-framework/wiki/Logging) (SQL Server or JSON files)

- Periodic advertisements in either fixed or randomized time ranges

- Advertisement data can be **static**: up to 1 string, 1 embed and up to 10 files (DM / text channels) or 1 audio file (voice channels)
  
   or  **dynamically obtained** via the [**data_function**](https://github.com/davidhozic/discord-advertisement-framework/wiki/Decorators#frameworkdata_function) (returns any of the above types)