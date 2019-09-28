# SHOW (jBash command)

Use this command to show debug information about the loaded GML structures.

* use with _items_, _rooms_, _panels_ and _sounds_ for a list the entries from the given structure.

You then get a list with all entries in that structure.  

* Show debug information about a specific entry with _item x_, _room x_, _panel x_ or _sound x_,
where _x_ is the id given in the list or the intern name given in the list.

Short:  
For a list, use an _s_ at the end of your structure name: _show itemS_  
For a specific entry, use the id or intern name of your entry and leave the _s_ out: _show item 10_

## Examples
`show items`  
`show item 0`  
`show item my_item`  

`show sounds`  
`show panels`  
`show rooms`  

Next: The [[jump|CMD_JUMP]] command.