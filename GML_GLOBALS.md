
## Global Values
There are some global values you need to consider. Some values can be set with more than one name but only the primary one will be taken if both are present.

Optional parameters have a default value.

<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>Description</td></tr>
<tr><td>GMLS</td><td>---</td><td>[empty array]</td><td>Array with the paths and names of additional GML files to load. You can use this tag in the additional files, too, to load even more additional files. It will include the directory of the file so you don't need to use the FOLDER tag everywhere.</td></tr>
<tr><td>STARTROOM</td><td>STARTLOCATION</td><td>---</td><td>The intern name of the startup location which is displayed when the page is loaded.</td></tr>
<tr><td>SCALE</td><td>SCALEFACTOR</td><td>1.0</td><td>The global scale factor which will be applied to all rooms and items. Actually, the scale factor of the last loaded file will be taken, if there are more than one.</td></tr>
<tr><td>ROOMS</td><td>LOCATIONS</td><td>[empty array]</td><td>Array containing all rooms with their values. See [[ROOMS|GML_ROOMS]].</td></tr>
<tr><td>ITEMS</td><td>---</td><td>[empty array]</td><td>Array containing all items with their values. See [[ITEMS|GML_ITEMS]].</td></tr>
<tr><td>SOUNDS</td><td>---</td><td>[empty array]</td><td>Array containing all sound-files. See [[SOUNDS|GML_SOUNDS]].</td></tr>
<tr><td>PANELS</td><td>---</td><td>[empty array]</td><td>Array containing all panels. A panel is a text box with several buttons to choose from. See [[PANELS|GML_PANELS]].</td></tr>
</table>

Next: [[SOUNDS structure|GML_SOUNDS]]