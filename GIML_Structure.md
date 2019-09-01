# The GIML structure

This article explains the construction of typical GML-files. Also, you may need some background images, item images and sound files. A GIML file should have _.gml_ or _.giml_ as file ending and is built up on [JSON](https://json.org).

## Contents
* [[Introduction|GIML_Structure#Introduction]]  
* [[Direct Links|GIML_Structure#Direct Links]]  
* [[It's plain JSON|GIML_Structure#It's plain JSON]]  
* [[Global Values|GML_GLOBALS]]
* [[The Sounds|GML_SOUNDS]]
* [[The Locations/Rooms|GML_ROOMS]]
* [[The Items|GML_ITEMS]]
* [[The Panels|GML_PANELS]]
* * [[Panel Buttons|GML_PANELS#Panel Buttons]]
* [[Example File|GML_Example]]

# Introduction
The interpreter usually loads some values from a .gml-file. It then uses the directory of this file as base directory and loads all the other images and stuff seen from there.

Those commands and values are created as is, when they are needed or could be used, and no warrantries given. ;)

The interpreter makes use of the JavaScript [jBash](https://github.com/ben0bi/jBash) console system to call the functions from the GML-items. GIMLI uses jBashs command registering and issuing mechanism for its own needs. Maybe there will be another, own, parser later, which also takes care of the actual (issuing) item. Right now, only global commands can be issued. You can make use of command parameters, though.

The scripts will NOT be loaded right now, you need to load and register them manually. Later there will be a script directory given in the gml file.

## Direct Links
You can add a room name as key to your (HTML-)URL*. E.g.: _.../index.html?my_room_1._ It just gets the first parameter without value - the key is the value. The interpreter will then jump to this room (Here: _my_room_1_) instead of the start room given in your GML-files. So, you can interlink to your desired room between different GIML-pages on different servers, or even between HTML and GIML pages. It checks very primitive right now. ;)

*As mentioned on other places, this is just a JavaScript-Prototype for the GIML-structure. You need to call _index.html_ in the _interpreter_-directory to get the interpreter "up and running". The GML-page will be loaded/called from inside the _index.html_ until GIML has native browser support. You need to modify the path to your GML in the _index.html_ right now, not "from outside" like in a "normal" URL call. But you can change the room from "outside", that is what this chapter is about. Also, it does not work very well right now, because the loading process maybe "intercepts" the direct link call.

## It's plain JSON
GML files are written in the JSON format so they can be loaded by just anything and are human readable and easy to edit.  

The script-functions for the items are written in JavaScript which makes them compatible for all browsers. They will be loaded into the jBash-command structure to be used with the items. See the built-in _jump_ (GIMLI) and _link_ (jBash) commands.  

That means, you register your JavaScript function into jBash and then use jBash for scripting.  

All GIML command names will be converted to uppercase.  
All jBash commands will be converted to lowercase.  

Since Version 0.5.x, all scripts have to be in an array (_SCRIPT_-"event" in _ITEMS_ and _PANELS_). So you can use multible script lines. IF condition is in planning phase ;). All versions < 0.5 use ONE script line and no array.

Next: [[Global values|GML_GLOBALS]]