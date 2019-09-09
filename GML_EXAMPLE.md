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

First we set the start location for this whole GML construct. This one and the global scale factor have only to be given once.

All you REALLY need is just one room where the _STARTLOCATION_ points to. All other tags and arrays can be omitted.
E.g. if you just have rooms and items, you do not need to create the _SOUNDS_ and _PANELS_ array.

Then two other GML files will be loaded, _cellar.gml_ and _backhouse/garden.gml_.

After that comes the _LOCATIONS_ array. Two rooms will be created there, the "Start Room" and the "Second Room". You can omit the _FOLDER_ tag when the images reside in the same folder like the GML file.

Then, the _ITEM_ array with two items is created. The _About Sign_ will open the PANEL given below, and the _A Door_ item will jump to the "Second Room". The scripts executed will be explained in the next section.

Then comes the _SOUNDS_ array with one sound and after that the _PANELS_ array with one panel in it. The panel has two buttons. One of them just hides the panel, the other one opens the github website.

Note that EVERY ARRAY ENTRY except for the panel buttons MUST HAVE AN INTERN NAME! This name must be unique in the given array, also counting the members of other files.

Next: [[Scripting with GML|SCRIPTS]]