# The ROOMS/LOCATIONS structure

This is the most important structure because it delivers the background image which defines the size of
the shown GML-"page". The size is important for defining the scroll boundaries and other stuff.

Create an array named _ROOMS_ or _LOCATIONS_ in your GML structure and fill it with entries constructed of the following values:

<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>Description</td><td>mandatory</td></tr>
<tr><td>BGIMAGE</td><td>---</td><td>---</td><td>The rooms background image file name. If it is bigger than the screen (scaled), it will be scrollable. You absolutely need to specify a background image because all the screen size and scale stuff will be done with its size.</td><td>YES</td></tr>
<tr><td>INTERN</td><td>---</td><td>---</td><td>The intern name of the room, which is used by the interpeter and by scripts. This name has to be unique.</td><td>YES</td></tr>
<tr><td>NAME</td><td>---</td><td>---</td><td>The name of the room which is displayed to the user. Not used yet.</td><td>No</td></tr>
<tr><td>FOLDER</td><td>---</td><td>---</td><td>The directory with this rooms content images (actually only the background image). Seen from the directory of "this" GML-file.</td><td>No</td></tr>
<tr><td>SCALE</td><td>SCALEFACTOR</td><td>1.0</td><td>The scale factor applied to this rooms images and items. Multiplied with the global scale factor.</td><td>No</td></tr>
</table>  

Next: The [[ITEMS|GML_ITEMS]] structure  

## Developer: Rooms in code

As of version 0.7.0, each GML structure has its own parser.

The parser for the rooms is GMLParser_ROOMS.

Add the parser to your project with:  
`GMLParser.addParser("ROOMS",new GMLParser_ROOMS());`

Get the parser for getting values:  
`var rooms = GMLParser.getParser("ROOMS").rooms;`  

As you see, you get the rooms-array from the "ROOMS" parser.  

Each item in this array has the following entries:  
<table>
<tr><td>GML Name</td><td>Parser value/function (rooms[x].Y)</td></tr>
<tr><td>INTERN</td><td>getIntern()</td></tr>
<tr><td>NAME</td><td>roomName</td></tr>
<tr><td>FOLDER</td><td>folder</td></tr>
<tr><td>SCALE / SCALEFACTOR</td><td>getScaleFactor(outerscale)<br />setScaleFactor(newscale)</td></tr>
<tr><td>BGIMAGE</td><td>bgImageFile</td></tr>
</table>

The _folder_-variable contains the FULL path while the FOLDER-tag in GML contains a relative path.

Next: The [[ITEMS|GML_ITEMS]] structure