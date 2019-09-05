# The ROOMS/LOCATIONS structure

This is the most important structure because it delivers the background image which defines the size of
the shown GML-"page". The size is important for defining the scroll boundaries and other stuff.

Create an array named _ROOMS_ or _LOCATIONS_ in your GML structure and fill it with entries constructed of the following values:

<table>
<tr><td>mandatory</td><td>Primary</td><td>Secondary</td><td>Default</td><td>Description</td></tr>
<tr><td>YES</td><td>INTERN</td><td>---</td><td>---</td><td>The intern name of the room, which is used by the interpeter and by scripts. This name has to be unique.</td></tr>
<tr><td>No</td><td>NAME</td><td>---</td><td>---</td><td>The name of the room which is displayed to the user. Not used yet.</td></tr>
<tr><td>No</td><td>---</td><td>---</td><td>The directory with this rooms content images (actually only the background image). Seen from the directory of "this" GML-file.</td></tr>
<tr><td>YES</td><td>BGIMAGE</td><td>---</td><td>---</td><td>The rooms background image file name. If it is bigger than the screen (scaled), it will be scrollable. You absolutely need to specify a background image because all the screen size and scale stuff will be done with its size.</td></tr>
<tr><td>No</td><td>SCALE</td><td>SCALEFACTOR</td><td>1.0</td><td>The scale factor applied to this rooms images and items. Multiplied with the global scale factor.</td></tr>
</table>  

Next: The [[ITEMS|GML_ITEMS]] structure