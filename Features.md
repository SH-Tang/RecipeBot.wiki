These basic features are available for every user in the server.

# `/help`
Displays the available commands for the bot. An example:

![](https://github.com/SH-Tang/RecipeBot/blob/master/docs/Wiki/Features/HelpCommand.png)

The following information:

* Author name, avatar and URL redirect when the author name is clicked on
* The URL redirect when the "Available commands for..." is clicked on

are configurable by the `BotInformation` section as documented by [Deployment](https://github.com/SH-Tang/RecipeBot/wiki/Deployment#botinformation-optional).

# `/recipe`
This command is invoked by providing a mandatory recipe category and an optional image as an attachment. A dialog spawns once the invocation is succesful and the dialog allows the user to provide the following data for their recipe:

* The title
* The ingredients
* The cooking steps
* _(Optional)_ Additional notes
* _(Optional)_ Tags

Do note that the command makes use of the Discord API which has certain limitations. For more information about the limitations, see [this page](https://github.com/SH-Tang/RecipeBot/wiki/Home#limitations).

## Categorising
The user invoking the `/recipe` command is required to submit a recipe category. This category is subsequently used to format the embed text box message as an indication. 

The following categories are supported:

* Fish
* Meat
* Drinks
* Pastry
* Dessert
* Snack
* Vegetarian
* Vegan
* Other

with the following colour features:

Light mode             |  Dark mode
:-------------------------:|:-------------------------:
![](https://github.com/SH-Tang/RecipeBot/blob/master/docs/Wiki/Features/LightMode.png) | ![](https://github.com/SH-Tang/RecipeBot/blob/master/docs/Wiki/Features/DarkMode.png)

# `/recipe-list`
Lists all the saved recipes:

![](https://github.com/SH-Tang/RecipeBot/blob/master/docs/Wiki/Features/recipe-list.png)

# `/recipe-list-by-category`
Similar to the `/recipe-list` command, but filters the available recipes based on the category.

# `recipe-list-by-tag`
Similar to the `/recipe-list` command, but filters the available recipes based on the tag. Use the `/tag-list` command to retrieve all available tags to filter on.

# `recipe-list-by-tag-id`
Similar to the `/recipe-list` command, but filters the available recipes based on the tag id. Use the `/tag-list` command to retrieve all available tag ids to filter on.

# `/recipe-get`
Retrieves a single recipe based on a given recipe id. This command returns an error message when the id does not exist. To list all the available ids, use the `/recipe-list` or its variants.

# `/tag-list`
Lists all the tags that are saved: 

![](https://github.com/SH-Tang/RecipeBot/blob/master/docs/Wiki/Features/tag-list.png)