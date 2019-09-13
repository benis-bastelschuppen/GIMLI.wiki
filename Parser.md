As of v0.7.0, the parser and the interpreter are separated.

The main functionality of the parser is to load in additional files and execute your main function after all the files were loaded. While loading, all registered parsers will parse "the shit" out of your files.

As mentioned, the parser structure can hold your own individual parsers. For that, you need to create a class and add the functions _parseGML(json, rootPath)_ to it. Then you register your parser in the _GMLParser_ module and load your files.

You can add all the standard GML-parsers: ROOMS, ITEMS, SOUNDS and PANELS. They are NOT added automatically so you can define your own data structures.

You will get your data out of the parser you write. That means, you parse the json data into variables which you define in your parser.

Here is an example:

<pre>
var myParser = function()
{
   this.value1 = 0;
   this.value2 = [];

   this.parseGML(json, rootPath)
   {
      // get the data for value1 and value2 here. Fill your arrays here, etc.
      // example:
      if(__defined(json['VALUE1']) // check if the value is defined.
         this.value1 = json['VALUE1'];
   }
}
</pre>

Ok. This is our own parser which gets the _value1_ out of the global structure.
You need to go into your structures "by yourself". You ever get the whole file structure to the parser.

Now we load a GML file and get the _value1_ for example purposes.

<pre>
// first we need to register the parser if it is not already registered.
GMLParser.addParser("MYPARSER", new myParser());

// then we load the "index" file, which may have references to other files.
// after all the files are loaded and parsed, the "main" function will be called.
PARSEGMLFILE("myFile.gml", new function() 
   {
       console.log("all gml files loaded. do something with the data here.");
       // and here is your value1, just get the parser with the name given above:
       var value1 = GMLParser.getParser("MYPARSER").value1;
   });
</pre>