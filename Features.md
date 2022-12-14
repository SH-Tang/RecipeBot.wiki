The RecipeBot contains the following features:

# `/help`
Displays the available commands for the bot. An example:

![](https://github.com/SH-Tang/RecipeBot/blob/feature/documentation/docs/Wiki/Features/HelpCommand.png)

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
![](https://github.com/SH-Tang/RecipeBot/blob/feature/documentation/docs/Wiki/Features/LightMode.png) | ![](https://github.com/SH-Tang/RecipeBot/blob/feature/documentation/docs/Wiki/Features/DarkMode.png)