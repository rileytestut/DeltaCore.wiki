Warning: Page still under construction

# Delta Custom Skins

Delta Emulator Controllers were designed with the purpose of allowing custom skins to be produced. This allows anyone to create their own skins that may or may not resemble a controller and map the button presses however they want.

## Skin Basics

All delta skins are contained in (.deltaskin) files like Standard.deltaskin for example. These are actually just (.zip) files with the extension renamed. So if you if change the extension name back to (.zip) you can now access the files contained within. These files should include images of different sizes and orientations and a the info.json file.

The info.json contains all the necessary information for a skin to function, excluding the images. This information includes:
* Name
* Indentifier
* GameTypeIdentifier
* Image Names
* Button Mappings
* Whether landscape supports opacity
* Whether the skin should be displayed in debug mode

(Don’t worry if you’re already confused, all of these will be explained further in this tutorial.)

As you can tell from the extension, this file is a JSON file. Although JSON files are primarily used by web services to transfer data, it was chosen to be used in Delta skin files due to its simplicity. Everything in this tutorial can be done via the included text editor on your computer, but it's strongly recommended you use an application designed to open and edit JSON files, as this is much less error-prone (and easy!). If you're using a Mac, Cocoa JSON Editor is what is used to make the JSON files for the included skins, but any other JSON editor will work fine.

Open up the info.json file and you should see these five items.

* name
* indentifier
* gameTypeIdentifier
* debug
* representations

In this section, we’ll focus on the first 4.

**name**

This item is rather self-explanatory, this is what the skin will be called within Delta’s skin selection menu. Replace the name with whatever you would like to name your skin an then save.

**identifier** (needs revision for accuracy)

This is how Delta internally uses and stores skin files. To ensure that one skin doesn't overwrite another skin, each skin identifier should be unique. For example, the default Delta skins have the identifier com.Delta.gba.standard.

**gameTypeIdentifier** (needs revision for accuracy)

This is how Delta further determines the compatibility of each skin and identifies it. Similar to the identifier, the goal is for each gameTypeIndentifier to be unique. Apple recommends using the reverse-DNS format (com.[designer name].[skin name]) when making an app identifier, so we recommend doing the same for skin identifiers. For example, the default Delta skins have the gameTypeIdentifier com.rileytestut.Delta.game.gba.

**debug**

This determines whether the skin should be displayed in “debug mode.” By default this is set to false, but when set to true, Delta will overlay red squares on top of where the buttons are mapped to. It’s recommended that you set this to true while making your skin, so that the buttons can nicely match up with the image.

![Debug Mode Enabled](/rileytestut/)

## Images

Almost every time you create or modify a skin, you'll be changing the images that are displayed when actually using the skin. Luckily, changing the images is rather straightforward!

Delta detects what orientations are supported in a skin by the presence of the portrait and landscape items in the info.json file. If you wanted to have a portrait-only skin, you'd need to delete the landscape item; similarly, if you wanted to have a landscape-only skin, you'd need to delete the portrait item. Of course, if you wanted to support both orientations, you don't need to delete either.

It is suggested that you close all brackets (using the arrows found on the left side of the JSON editor) for the purpose of readability.

On the info.json file, contained within “representations,” open up the device (iPad/iPhone) of your choice and the orientation of your choice (typically by clicking an arrow to the left of the name). Once opened up, you'll see three new items:

* assets
* items
* mappingSize
* extendedEdges
* translucent

For the purposes of this section, we will only focus on the **assets** and **translucent** items.

**translucent**

You can determine whether the orientation you're editing should support Delta's customizable opacity feature. Typically, only landscape skins that go on top of the game screen support this feature, but there's nothing stopping you from enabling it on other types of skins, or even disabling it for your own landscape overlay skin. To enable this feature, set the value to true. If you want to disable this feature, set it to false.

**assets** (could use updated information)

The assets section is used to load the controller skin images. It should be in this format "resizable" : "name_of_file" In the standard skins it looks like this  "resizable" : "iphone_landscape.pdf" and we __strongly__ recommend that you name your images in a similar naming convention. But you can change the names of your images to anything you want so long as each one is unique and your info.json file reflects that name.

If all you want to do is change the images of an existing skin or one of the "default" templates, at this point you have all the necessary pieces to make your skin, and can skip to the Finishing the Skin section below to learn how to turn these files into an actual .deltaskin file. However, if you want to customize the button mapping for your skins, carry on into the next section, **Mapping Buttons.**

**Mapping Buttons**

Congratulations, if you have gotten this far in the tutorial, you know enough to make simple modifications of how a skin looks. However, skins offer more than just the ability to switch out images; they also give you full control over exactly where the buttons should go, how big they should be, and also where the game screen itself should be placed. Combining all of these, you can create very unique (read: strange) layouts for your skins, or maybe just make the game screen a bit smaller when in landscape mode. The point is, skins were designed to be flexible, and this section will show you just how to take advantage of everything!

Now, let's take a look at the format of how each button is mapped. Open any button up, and you should see four or five items:

• x 
• y 
• width 
• height 
• extendedEdges (certain button mappings in the default skins may not have this)

The first four items define the exact location of the button in the image in pixels, with no padding around it. The extendedEdges item is something special that we use to add padding around the buttons to increase the touch area, but we'll look at that later.

Everything on each skin is mapped in __points.__ On regular displays one point is one pixel but on retina displays, one point is actually four pixels; two pixels wide and two pixels tall. So even though the iPhone image is 640 x 480 pixels, everything should be mapped as if it were 320 x 240.

