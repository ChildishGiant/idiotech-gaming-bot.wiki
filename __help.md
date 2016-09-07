# Classes:
* helpHelp
* rollHelp
* jokeHelp
* timeHelp
* youtubeHelp
* giveawayHelp

## Each contains:
### Call - the base word used to call the command 
Example from source: `__help.rollHelp.call`
### helpText - the help text for that command
Mainly used in **getHelp()**

# Functions:
### getHelp(commandString) - Takes a **string** and returns the help for that command
Example from source: `__help.getHelp("roll")`
### commandError(command) - Takes a **module** and returns a formatted error message
Example from source: `__help.commandError(roll)`