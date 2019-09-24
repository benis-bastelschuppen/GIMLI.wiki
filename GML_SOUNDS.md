# The SOUNDS structure

This is the most easy structure, so it comes first.

A SOUND just contains a filename and an intern name.

Create an array named _SOUNDS_ in your GML structure and fill it with entries constructed of the following values:

<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>Description</td></tr>
<tr><td>INTERN</td><td>---</td><td>---</td><td>The intern name of the sound, which is used by the interpeter and by scripts. This name has to be unique.</td></tr>
<tr><td>FILE</td><td>---</td><td>---</td><td>The name of the file which should be played.</td></tr>
<tr><td>FOLDER</td><td>---</td><td>---</td><td>(OPTIONAL Parameter) The directory containing the sound file. Seen from the directory of "this" GML-file.</tr></td>
</table>

Next: The [[LOCATIONS|GML_ROOMS]] structure  

## Developer: Sounds in code

As of version 0.7.0, each GML structure has its own parser.

The parser for the sounds is GMLParser_SOUNDS.

Add the parser to your project with:  
`GMLParser.addParser("SOUNDS",new GMLParser_SOUNDS());`

Get the parser for getting values:  
`var sounds = GMLParser.getParser("SOUNDS").sounds;`  

As you see, you get the sounds-array from the "SOUNDS" parser.  

Each item in this array has the following entries:  
<table>
<tr><td>GML Name</td><td>Parser value/function (sounds[x].Y)</td></tr>
<tr><td>INTERN</td><td>getIntern()</td></tr>
<tr><td>FILE</td><td>soundFile</td></tr>
<tr><td>FOLDER</td><td>folder</td></tr>
<tr><td>**</td><td>audio</td></tr>
<tr><td>***</td><td>duration</td></tr>
</table>

The _folder_-variable contains the FULL path while the FOLDER-tag in GML contains a relative path.

** The audio data loaded from the FILE-name (in the interpreter).  
*** The duration of this audio file. (Calculated in the interpreter.)

Next: The [[LOCATIONS|GML_ROOMS]] structure