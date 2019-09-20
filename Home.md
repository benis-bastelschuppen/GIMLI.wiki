# GIML[i] Documentation
## Game Induced Markup Language [interpreter]

_This wiki is under construction, please be patient._
_You can refer to the documentation in the repository meanwhile._

You can read this wiki like a book: At the end of each page is a "Next"-link, so you can learn GML the...right way. :)

This is the GIMLI test site up and running (to give you the right feeling just from start):  
[http://ben0bi.dlinkddns.com](http://ben0bi.dlinkddns.com)  
(note that I do not have an SSL-certificate and I am to lazy to set that up, so sorry for the lacking "s" in the http.)  

_As of after v0.6.00 I am thinking about making a standalone GML parser where you can get the data for your own game which is made in Unity or something other which uses JavaScript. GML can then serve as multi-purpose-game-data structure. You could then just parse all GMLs and get your desired array...or something like that. I am also thinking of including tilesets and tilemaps (maps made up with tiles from a tileset). Just for your information, stay tuned. :)_

## Contents:  
* [[Coming Up: The Parser|Parser]]
* [[What is GIML[i]?|Home#What is GIML[i]?]]
* * [[A little example|Home#A little example]]
* * [[GML structures (overview)|Home#GML structures]]
* [[Installation]]  
* * [[CORS problems|Installation#CORS Problems]]  
* * * [[Disabling CORS for local testing.|Installation#Disabling CORS for local testing]]
* [[GML File Structure|GIML_Structure]]
* * [[GLOBAL VALUES|GML_GLOBALS]]
* * [[SOUNDS|GML_SOUNDS]]
* * [[ROOMS|GML_ROOMS]]
* * [[ITEMS|GML_ITEMS]]
* * [[PANELS|GML_PANELS]]
* * [[Example File|GML_EXAMPLE]]
* [[Scripting with GML|SCRIPTS]]
* [[About]]  

## What is GIML[i]?

GIMLI is short for "Game Induced Markup Language Interpreter" and is also the name of a dwarf from "The Lord of the Rings" from J.R.R. Tolkien.

So, it is a markup language like HTML. This JavaScript-interpreter is just a prototype to show the functionality of a GIML-page. I would like to have a real GIML-Browser in the end, maybe a fork of the FireFox-Browser which natively understands the GML, so that there has to be no html web page "around" it like now.

Game induced means that there are images and the web page is interactive. It is not only text with some images beneath it, like a page of a book, but images with images on them which can be interactively used like in a point&click-adventure game.

As of version 0.7.00, there is a standalone [[Parser]]. GML and the interpreter are completely optional for that - you can get your own data out of it for your own purposes. The benefit of this parser is, that you can incorporate "header-files" into your structure and if you code it right, you can make almost the whole game(-structure) only with gml files.

This is a typical (extra pixelated) GIMLI-page opened with this interpreter:  
![GIMLI Demo Image 1](https://raw.githubusercontent.com/ben0bi/GIMLI/master/documentation/GIMLI_image_1.png)

For that, a GIML-page does not only contain one or more GML (alike HTML) files but also a file structure with much images put into there. The GML files only describe, how and when those images are loaded and placed, and what the items can do when there is a click.

In short, a GML file contains some global variables, some locations with their own variables and some items with their own variables, which all will be put and linked together by the interpreter to create a view like in an old adventure game (E.g. Monkey Island). Also, since v0.2.x, there is a sound-bank for playing sounds after a click on an item, and more.
And since v0.5.x there are panels to show text and make dialogues/multiple choice decisions.
There are no visible user characters included yet but you can browse a GML page somewhat like in the game "Myst".

![GIMLI Panel](https://raw.githubusercontent.com/ben0bi/GIMLI/master/documentation/GIMLI_panel.png)

Note that a GIML page runs on the client side. It does not need any PHP or NodeJS server stuff (right now) and no complex framework like Symfony is needed. Also, NO cookies are involved and no user login or other database stuff is needed on the core system.

GML shall introduce a new way of making websites: More like a game and less like a book.

"Game Induced" means, that you use the website more like a game (GIMLI is point&click-adventure-alike) than a "book with images".
Because nowadays most websites look like a book: There is some text, there are some fields to pick/fill in, also with text, and there is a description image beneath some text. But I remember another Internet from "the movies", the old cyber-movies where there was no real internet (in real life) yet. In the movies vision of the internet, you fly through 3d "cities of files" and have a lot of fun just flying through that infrastructure. See "Johnny Mnemonic" for reference.

But GIML[i] is another "another" type of internet: A typical GIML site looks like an old adventure but lacking the characters.
Everyone can use Paint or even Photoshop/Gimp/Inkscape. So it is better to make a 2d representation, for that more "websites" may pop up with GIML as background "engine". To make a 3D model takes more effort than to put some pixels into a paint image. I personally did not get how to make a model in "Second Life" back in the days, so I left it...

GIML[i] is based on the vision of the community "website" seen in "Halt & Catch Fire".

## A little example
In your "old" amazon store, you can pick stuff somewhat like in an "extended" paper catalogue. There are some product images with some text benath it, like in a book. Only difference is the little search box on the top and, of course, the "interactivity" of the search results, which you do not have in a book. For amazon that's good because they have no "trade buildings".  

But your local groceries store could be made online wit GML. Some photos of the whole store. Then highlight each product on the photos (create _ITEMS_). Each click on a such highlighted _ITEM_ would put that item into the shopping cart. Also, maybe a nice sound would play. Last you only need one _PANEL_ for the payment process. And then the end-user just walks through that store like in an adventure game and can buy..real stuff. Also, each item could open an info _PANEL_. I think, just only to see that online groceries store would be an experience, without buying anything...

## GML structures

GML actually provides you with 4 structures:
A _ROOM_ can be filled with _ITEMS_. _ITEMS_ can play _SOUNDS_ and run scripts. _PANELS_ can be opened by script.

* A _ROOM_ just has a background image. Ok, there are some more props, but that's about it. _ROOM_s are the "pages" of a GIML-site.
* An _ITEM_ is an image where the mouse can move over, which can be highlighted, show some text and play a _SOUND_ when clicked, beneath executing a script. _ITEMS_ must be placed into _ROOM_s.

* There is a _SOUNDS_ structure with the names and filenames of sounds which can be played.
They can yet only be played while clicking on an item but it is planned to make a script command for playing sound and background music, and also to build a BGM (BackGroundMusic) tag into the _ROOM_-structure.

* And last but not least there are PANELS. PANELS are meant to show text and create dialogues or other informational blocks of text. A Panel has some text on the upper side and some buttons on the bottom to click on. PANELS can be shown by clicking on an ITEM.

* Scripts are made up of commands for the [jBash-console](https://github.com/ben0bi/jBash) system. You can easily add new commands with JavaScript functions to execute. All this script commands can also be directly executed in the console window of the interpreter.

## The "big" difference to HTML
The big deal is really not so big: Instead of checking just a square for collision, like with a link-div or button, we check each item pixel for pixel if the mouse is over it. If the pixel is transparent, there is no collision. And with that little trick, we can throw images over images as links and (if the non-alpha pixels do not collide) without great effort, really fast produced.

Example: I have a room image. I want to highlight something in that room, when the mouse is over it and something other, too. So, I just cut out the stuff with GIMP, make it on a new layer, with another color, and save only that layer as item image. Now I have an image THE SAME SIZE as the room image, but only with some 10 pixels which are not transparent. And there are other images like that, all "over each other". I do not have to care about the position of the items, because I can put the "whole" room sized images with just the relevant pixels ALL on position 0,0. That saves a lot of time, from the web designer view. And to save disk space, I can make the sizing and positioning later, If I really want to.

Next: [[Installation]]
