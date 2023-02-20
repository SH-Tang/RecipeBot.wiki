Welcome to the RecipeBot wiki!

# Limitations
As the RecipeBot makes use of the Discord API, the following limitations apply. The bot will return an error as an ephemeral message when the bot cannot succesfully respond.

For the `/help` command: 

* The title of the bot must be less or equal to 256 characters
* The author name must be less or equal to 256 characters

For the `/recipe` command, the following limits apply: 

* The title of the recipe should be less or equal to 256 characters
* The value of each field (e.g. Ingredients, Cooking Steps, etc) in the dialog must be less or equal to 1024 characters
* The value of the total characters of the tags (including the category) must be less or equal to 2048 characters
* The total length, which is the sum of the title, every value of each field, the amount of characters of the tags and the length of the user name must be less or equal to 6000 characters. 

For more information see also the [Discord Developer Portal](https://discord.com/developers/docs/resources/channel#embed-object).