# The ITEMS structure

This is the most complex structure until now.

An item has 3 images. You need to define at least one.  

First there is the image which is shown when there is no collision. This image will also be taken as collision image if none is given explicitly. You may omit this image if you set a collision image explicitly.

Second, there is the mouseover image. This image will be shown when there is a collision with the mouse. You may omit this image.

Third, there is the collision image. This image will never be shown, but it will be tested for mouse collision.  

Also an item can have a script consisting of one or more lines of jBash-commands and their parameters.  

You can create as much (single) item entries as you want. The parameters of an item are explained below:

<table>
<tr><td>Primary</td><td>Secondary</td><td>Default</td><td>mandatory</td><td>Description</td></tr>
<tr><td>INTERN</td><td>---</td><td>---</td><td>YES</td><td>The intern name of the item, which is used by the interpeter and by scripts. This name has to be unique.</td></tr>
<tr><td>NAME</td><td>---</td><td>---</td><td>No</td><td>The name of the item which is displayed to the user. This is the text which is displayed above the mouse when the user moves the mouse over the item.</td></tr>
<tr><td>FOLDER</td><td>---</td><td>---</td><td>No</td><td>The directory with this items content images. Seen from the directory of "this" GML-file.</td></tr>
<tr><td>IMAGE</td><td>---</td><td>---</td><td>No if collision image is set.</td><td>The main image of the item which is visible when there is no mouseover. If no mouseover and/or no collision image is determined, the interpreter will take this one for it.</td></tr>
<tr><td>OVERIMAGE</td><td>---</td><td>{IMAGE}</td><td>No if main image is set.</td><td>The mouse over image of the item which is visible when the mouse is over this item. If no mouseover image is determined, the interpreter will take the main image for it.</td></tr>
<tr><td>COLLISION</td><td>COLLISIONIMAGE</td><td>{IMAGE or OVERIMAGE}</td><td>No if main or mouseover image is set.</td><td>The collision image of the item. You can use only the collison image for e.g. open doors. Vice-versa, it will take the main image as collision image if none is given. The collision image will not be visible, but the interpreter will take its size for the item size and check its pixels for collision on mouseover. You do not have to determine one when the collision area is the same as the visible area of the main image. If no collision image and no main image is present, it will take the mouseover image as collision image.</td></tr>
<tr><td>ONCLICK</td><td>SCRIPT</td><td>[empty array]</td><td>No</td><td>This array of text lines will be given to the jBash-parser when the item is clicked. You can issue all registered jBash-commands.</td></tr>
<tr><td>SOUND</td><td>---</td><td>---</td><td>No</td><td>The intern name of the sound to play when the item was clicked. The sound must be loaded into the SOUNDS-array, see above.</td></tr>
<tr><td>DELAY</td><td>---</td><td>1.0</td><td>No</td><td>Fraction of the SOUND to play BEFORE the item is clicked. Vice-versa: The item waits this fraction of sound length, until it will issue the click function. Leave 1.0 for links because they will not play full elsewhere.</td></tr>
<tr><td>ROOM</td><td>LOCATION</td><td>[empty array]</td><td>YES</td><td>Array with the exact location of the item: _["room _name", x, y]_. X and Y can be omitted.</td></tr>
<tr><td>DESCRIPTION</td><td>---</td><td>---</td><td>No</td><td>A description of the item. Not used yet.</td></tr>
<tr><td>SCALE</td><td>SCALEFACTOR</td><td>1.0</td><td>No</td><td>The scale factor applied to this item. Multiplied with the global and room scale factor.</td></tr>
</table>

Next: The [[PANELS|GML_PANELS]] structure

Next: The [[PANELS|GML_PANELS]] structure