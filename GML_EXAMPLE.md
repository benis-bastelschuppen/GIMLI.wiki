# GML Example

This is an example for a gml file with 2 rooms, 2 items, a panel and a sound:  

<pre>
{
	"STARTLOCATION":"start_room",
	"SCALE": 2.0,
	"GMLS": ["cellar.gml", "backhouse/garden.gml"],
	"ROOMS": [
		{
			"NAME": "Start Room",
			"INTERN": "start_room",
			"BGIMAGE": "startroom.png",
			"FOLDER": "rooms/startroom/"
		},
		{
			"NAME": "Second Room",
			"INTERN": "second_room",
			"BGIMAGE": "secondroom.png",
			"FOLDER": "rooms/secondroom/"
		}
	],
	"ITEMS": [
		{
			"NAME": "my item 1",
			"INTERN": "my_item",
			"IMAGE": "item.png",
			"OVERIMAGE": "item_over.png",
			"FOLDER": "items/myitem/",
			"LOCATION": ["start_room", 100,100],
			"SCRIPT": ["link to https://github.com/ben0bi"],
			"SOUND": "sound_of_glory"
		},
		{
			"NAME": "About Sign",
			"INTERN": "my_about_sign",
			"IMAGE": "about.png",
			"COLLISIONIMAGE": "panel_over.png",
			"FOLDER": "items/myabout/",
			"LOCATION": ["start_room", 50,50],
			"SCRIPT": ["panel panel_about closeall"],
		},
		{
			"NAME": "A door",
			"INTERN": "door",
			"COLLISIONIMAGE": "door.png",
			"FOLDER": "items/door/",
			"LOCATION": ["start_room", 200,50],
			"SCRIPT": ["jump to second_room"]
		}
	],
	"SOUNDS": [
		{
			"INTERN": "sound_of_glory",
			"FILE": "sound_of_glory.mp3",
			"FOLDER": "sounds"
		}
	],
	"PANELS": [
		{
			"INTERN": "panel_about",
			"TEXT": [
				"GIMLI by benobi in 2019 <br />",
				"https://github.com/ben0bi/GIMLI"
			],
			"//": "This is may be a legal comment. I dunno.",
			"BUTTONS": [
				{
					"//": "This is a legal comment.",
					"TEXT": "Close panel",
					"SCRIPT": ["panel closeall"]
				},
				{
					"TEXT": "Goto Github",
					"ONCLICK": [
						"panel closeall",
						"link to https://github.com"
					]
				}

			]
		}
	]
}
</pre>

First we set the start room. The start room is the one loaded with the last loaded gml file, where it is set. So if there is a start room in cellar.gml, it will take this one.  

Second there is a global scale factor which will be applied to all images. I use 2.0 to get some nice pixelated view.  

In the GMLs-Array, there are two file names. It will use the directory of this files (the second one) for loading stuff from that files. So you can forget about the FOLDER tag, which you see everywhere below.  

As you can see, the items are both located in the start room, but the second one has no image. It will only check mouseover on the collision image without displaying anything. The scripts of the items are jBash-commands with some parameters. The parameter "to" could be omitted. ;) The link opens a new, external, "normal" web page while the jump loads another location from the same gml file. The panel-command is there to show or hide text panels with buttons on them.  

Since v0.5.x, all script-lines need to be in an array. So you can execute multible script lines with just one click. You can use jBash as primitive "script language" now. :)  

{You won't get out of the second room with this file. There needs to be another door... ;) }  

The first item plays the loaded sound when it is clicked. It will wait for the sound to finish before it executes the scripted link. Whereelse, the sound would not play because the external page would be loaded instantly and overwrite the actual GIMLI-framework and thus the sound engine.  

You can include comments IN a structure, but not outside of it. Like in the PANELS section, it cannot be "its own panel" but it can be beneath the "TEXT" entry of a specific panel. Make comments in the innermost part of a structure. If it is on the outer part, it will maybe take the comment as structure member and crash. But if you put it into, e.g. a button member (see above) structure, it will just not check for it. Put the comment IN a {...} structure, not just outside of it. Comments can have all the names which are not used yet. I use "//" for them. But be aware: Comments are not a part of GIMLI, they just appear to be working.  

Next: [[Scripting with GML|SCRIPTS]]