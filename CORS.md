# CORS Problems

CORS means "Cross-origin resource sharing" and this technology mostly forbids you to load a resource, like an image, from another server than the given one. Also, CORS only applies to http(s):// and if you would like to test it locally without setting up a whole server infrastructure, you may run into problems because you use the file:// protocol.

Ok, first of all: The test site for that project (the GML-site which is loaded from the interpreter) is located *IN* the _interpreter_-folder just because of CORS. You would have to set up a CORS-paradigm on your server, if that folder would be outside of the other one. I don't want to make that just for testing (on several machines, locally) and so I fiddled out a way around CORSing. ;) Remember that the interpreter itself is just a prototype.

## Disabling CORS for local testing

### Firefox
On firefox you may need to fiddle in the settings.

Go to _about:config_  
Search for _security.fileuri.strict_origin_policy_ and set it to _false_  

I only use Firefox for developing.