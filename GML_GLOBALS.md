
## Global Values
There are some global values you need to consider. Some values can be set with more than one name but only the primary one will be taken if both are present.

Optional parameters have a default value.

<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>Description</td></tr>
</table>  
| GMLS | --- | [empty array] | Array with the paths and names of additional GML files to load. You can use this tag in the additional files, too, to load even more additional files. It will include the directory of the file so you don't need to use the FOLDER tag everywhere. |  
| STARTROOM | STARTLOCATION | --- | The intern name of the startup location which is displayed when the page is loaded.
| SCALE | SCALEFACTOR | 1.0 | The global scale factor which will be applied to all rooms and items. Actually, the scale factor of the last loaded file will be taken, if there are more than one.

ROOMS 	LOCATIONS 	[empty array] 	Array containing all rooms with their values. See below.
ITEMS 	--- 	[empty array] 	Array containing all items with their values. See below.
SOUNDS 	--- 	[empty array] 	Array containing all sound-files.
PANELS 	--- 	[empty array] 	Array containing all panels. A panel is a text box with several buttons to choose from.