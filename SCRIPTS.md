# Scripting with GML

The _ONCLICK_ / _SCRIPTS_ -array in an _ITEM_ or panel-button will execute commands in the jBash-system. When you press the console-link, you can input script commands directly. All the commands in the console are available for your scripts.  

Use _cmd_ to see all the registered commands.  

Use _man commandname_ to see a manual for the given command _commandname_.  

This is a screenshot of the console just after loading the start-room:
![GIMLI Demo Image 1](https://raw.githubusercontent.com/ben0bi/GIMLI/master/documentation/GIMLI_console.png)

Note that this is a pre-0.6.00 version where the loading process is a little wrong. You see that in the lines:
_"Issuing after load function..."_, which is BEFORE _"All GMLs loaded."_ It should wait for the loading, which it does after 0.6.00.

## Adding your own commands.

(TODO) Short: Just make a javascript function with one parameter, add it to jBash and call the jBash-command for it in the "SCRIPT" tag of your item or panel. Only global functions just right now. jBash commands can have several parameters separated by space. All parameters are given as a whole string to your function. They are described here in uppercase letters but converted to lowercase letters in the jBash-system.  

## Scripting commands
As of version 5.0.x you can use more than one script line for the onclick-event of your items or panels.
Some scripting commands are made for using as one-liner like e.g. "panel mypanel closeall", which closes all panels and then opens a new one (mypanel). You could now also use: "panel closeall" and then "panel mypanel" for the same effect. (But not vice versa because it would close the newly opened panel, too.)

## GML Commands

Those are the predefined commands exclusively made for GML. There are some others from jBash. You can see a list with all commands in the console with the "cmd"-command and look up the definition with the "man"-command.

* [[LOGLEVEL|CMD_LOGLEVEL]] - Control the output in the console with this command.
* [[SHOW|CMD_SHOW]] - Show debug info about something.
* [[JUMP|CMD_JUMP]] - Load another room.
* [[LINK|CMD_LINK]] - Load another website.
* [[PANEL|CMD_PANEL]] - Some functionalities concerning the panels. Used to show a panel.
* [[ITEM|CMD_ITEM]] - Some functionalities concerning the items.

Next: The [[loglevel|CMD_LOGLEVEL]] command.