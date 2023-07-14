# Definitions
- **Author** The creator of the source code behind the bot.
- **Bot Administrator** Defined as the entity who is responsible for administrering, and deploying the bot in a Discord server.
- **User** The users in a Discord server making use of the bot.
- **Bot** The RecipeBot

# General
To retrieve recipes, the *Bot* stores data from the commands. The *Author* offers the *Bot* as is, which means:

- There are no compiled binaries available, *Bot Administrators* wanting to deploy their version of the *Bot* can refer to [Deployment Instructions](https://github.com/SH-Tang/RecipeBot/wiki/%5B1%5D-Deployment), the [Discord Developer Portal](https://discord.com/developers/docs/intro) and the [Discord.Net](https://github.com/discord-net/Discord.Net) documentation.
- The *Bot* itself is not hosted by the *Author* and is not available to use in any Discord server without compiling and running your own instance.
- The *Bot* is intended to be used as a private instance. The *Bot* does not keep track of the Discord Server Ids where the information is coming from. As a consequence, the data could be acccessible by any server the *Bot* is active in when it is hosted as a public instance.

The *Bot Administrators* are responsible, but not limited to, safely hosting the *Bot*, the database file the *Bot* needs to access for read and write operations, and setting up procedures regarding data access and privacy policies according to their ruling privacy legislations. Under no circumstance the *Author* of this *Bot* is liable according to section 16 per GPL License:

>   16. Limitation of Liability.
>  IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MODIFIES AND/OR CONVEYS THE PROGRAM AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE PROGRAM (INCLUDING BUT NOT LIMITED TO LOSS OF DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY YOU OR THIRD PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER PROGRAMS), EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

# What information does the bot collect?
The *Bot* currently collects and persists the following information:

- Discord Snowflake Id of the *User*. This is an unique identifier used by Discord for every interacting object, see also [Discord Snowflakes](https://discord.com/developers/docs/reference#snowflakes).
- Information provided by the *User* by Discord's dialogues when entering recipe information.

# Why is the information needed?
The information is needed for the functionality of the *Bot*. The functionality currently entails:

- Retrieving (a collection of) recipes by a specific *User*.
- Displaying a retrieved specific recipe.

# Can (personal) information be modified or removed?

The *Bot* provides functionality for the *User*, Discord server admins or *Bot Administrators* of their own *Bot* instance to modify or remove data by means of a command. For more information about these options, see:

- [Features](https://github.com/SH-Tang/RecipeBot/wiki/%5B3%5D-Features#user-specific-options)
- [Admin features](https://github.com/SH-Tang/RecipeBot/wiki/%5B4%5D-Admin-Features)