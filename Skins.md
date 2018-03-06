# Delta Custom Skins

Delta Emulator Controllers were designed with the purpose of allowing custom skins to be produced. This allows anyone to create their own skins that may or may not resemble a controller and map the button presses however they want.

## Skin Basics

All delta skins are contained in (.deltaskin) files like Standard.deltaskin for example. These are actually just (.zip) files with the extension renamed. So if you if change the extension name back to (.zip) you can now access the files contained within. These files should include images of different sizes and orientations and a the info.json file.

The info.json contains all the necessary information for a skin to function, excluding the images. This information includes:
* Name
* Indentifier
* GameTypeIndentifier
* Image Names
* Button Mappings
* Whether landscape supports opacity
* Whether the skin should be displayed in debug mode

(Don’t worry if you’re already confused, all of these will be explained further in this tutorial.)

As you can tell from the extension, this file is a JSON file. Although JSON files are primarily used by web services to transfer data, it was chosen to be used in Delta skin files due to its simplicity. Everything in this tutorial can be done via the included text editor on your computer, but it's strongly recommended you use an application designed to open and edit JSON files, as this is much less error-prone (and easy!). If you're using a Mac, Cocoa JSON Editor is what is used to make the JSON files for the included skins, but any other JSON editor will work fine.

Open up the info.json file and you should see these five items.

* name
* indentifier
* gameTypeIndentifier
* debug
* representations

In this section, we’ll focus on the first 4.

**name**
This item is rather self-explanatory, this is what the skin will be called within Delta’s skin selection menu. Replace the name with whatever you would like to name your skin an then save.

**identifier**
This is how GBA4iOS internally uses and stores skin files. To ensure that one skin doesn't overwrite another skin, each skin identifier should be unique. Apple recommends using the reverse-DNS format (com.[designer name].[skin name]) when making an app identifier, so we recommend doing the same for skin identifiers. For example, the default GBA4iOS skins have the identifier com.GBA4iOS.default.

NOTE: You may be wondering why both the default GBA and default GBC skins have the same identifier, if that would mean one would overwrite the other. In actuality, the identifier only has to be unique for all of the same type of skin. This means a GBA skin and a GBC skin can have the same identifier but will be distinguished by the next item: the gameTypeIdentifier.



