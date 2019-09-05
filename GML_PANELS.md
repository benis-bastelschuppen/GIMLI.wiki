# The PANELS structure

The panels structure is there to display "raw" text with some buttons to decide from. Panels are to be shown by script, e.g. when you click on an item.  

You can use it for dialogues or just to show some "real" panel like the text on a road sign.  

In the global PANELS-array, you can create as much panel entries as you want with the following parameters and values:

<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>mandatory</td><td>Description</td></tr>
<tr><td>INTERN</td><td>---</td><td>---</td><td>YES</td><td>The intern name of the panel, which is used by the interpeter and by scripts. This name has to be unique.</td></tr>
<tr><td>TEXT</td><td>---</td><td>[empty array]</td><td>No</td><td>The text which is to be shown on the panel. It is in an array which will be linked together. The array is there that you can make line breaks in your GML file.</td></tr>
<tr><td>BUTTONS</td><td>---</td><td>[empty array]</td><td>No</td><td>The buttons which the user can click into. A button has a TEXT and a SCRIPT[S] (or ONCLICK) array which executes the given jBash command/s.</td></tr>
<tr><td>BUTTON</td><td>---</td><td>---</td><td>No</td><td>ONE (other) button which the user can click into. This can be used as shortcut for just one button on the panel. A button has a TEXT and a SCRIPT[S] (and/or ONCLICK) array entry which executes the given jBash command/s.</td></tr>
</table>

## Panel-Buttons

Every panel has its own BUTTONS array. A button is somewhat the same like an ITEM but without images. It displays a text button underneath the text of your panel.

Those are the values for a button:
<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>mandatory</td><td>Description</td></tr>
<tr><td>TEXT</td><td>---</td><td>[empty array]</td><td>YES</td><td>Array with the texts to display on the panel. The array entries will be combined together.</td></tr>
<tr><td>ONCLICK</td><td>SCRIPT[S]</td><td>[empty array]</td><td>YES</td><td>The jBash-command-lines to execute when this button is clicked.</td></tr>
<tr><td>SOUND</td><td>---</td><td>---</td><td>No</td><td>The intern name of the button to play when this button is clicked.</td></tr>
<tr><td>DELAY</td><td>---</td><td>1.0</td><td>No</td><td>How many fractions of the length of the sound to wait until the button executes its commands.</td></tr>
</table>

Next: A [[GML-Example|GML_EXAMPLE]] (Scripts will be explained after that.)
