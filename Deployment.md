A `.json`configuration file named `config.json` is necessary in order to run the `RecipeBot.exe.` This configuration file should be placed in the same directory as the `RecipeBot.exe`. The file contains the following elements:

```json
{
    "Token": "{Your Discord token for the Bot}",
    "ConnectionStrings":
    {
        "DefaultConnection": "Data Source={File path to the SQLite database}"
    },
    "CommandOptions":
    {
        "TestGuildId": "{TestGuildId}"
    },
    "BotInformation":
    {
        "BotName":"{Name of the bot}",
        "BotInformationUrl": "{URL where more information can be retrieved about the bot}",
        "AuthorInformation":
        {
            "AuthorName": "{Author name}",
            "AuthorAvatarUrl": "{The url of the author's avatar}",
            "AuthorUrl":  "{The url of the author}"
        }
    }
}
```

# Description of the json file
The configuration file contains the following elements:

## Token (mandatory)
This is the Discord token as provided by the Discord Developer portal.

## ConnectionString (mandatory)
| Key | Description |
|---|---|
| DefaultConnection | Set this to the path of the SQLite database to store and retrieve the data from. In case the database does not exist, the database is created by the application. |

## CommandOptions (optional)
| Key | Description |
|---|---|
| TestGuildId | Set this to a Discord channel to immediately test the bot and its slash commands. Global commands take an hour to register |

## BotInformation (optional)
| Key | Description |
|---|---|
| BotName | Name of the bot |
| BotInformationUrl | The url for more information about the bot when the `/info` command is invoked
| AuthorInformation.AuthorName | The name of the author of the bot that should be displayed when the `/info` command is invoked |
| AuthorInformation.AuthorAvatarUrl| The url of the author's avatar that should be displayed when the `/info` command is invoked |
| AuthorInformation.AuthorUrl | The url of the author of the bot that should be redirected to when the `/info` command is invoked |