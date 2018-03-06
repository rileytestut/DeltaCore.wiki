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

As you can tell from the extension, this file is a JSON file. Although JSON files are primarily used by web services to transfer data, it was chosen to be used in GBA4iOS skin files due to its simplicity. Everything in this tutorial can be done via the included text editor on your computer, but it's strongly recommended you use an application designed to open and edit JSON files, as this is much less error-prone (and easy!). If you're using a Mac, Cocoa JSON Editor is what is used to make the JSON files for the included skins, but any other JSON editor will work fine.

