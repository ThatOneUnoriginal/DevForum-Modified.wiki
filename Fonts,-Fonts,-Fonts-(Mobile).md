# Font Type
There are a vast array of fonts available on the internet, each with its own distinctive designs and characteristics. Whether their aim is to emulate the timeless look of traditional typography, enhance readability on digital screens, prioritize accessibility, captivate attention, or simply exude visual intrigue, custom fonts cater to a wide range of preferences and purposes.

With DevForum Modified (Mobile), you can change the Font Type to whichever one suit you.

## How to Change Font Type
1) Go to the Variables Section of the DevForum Modified Theme (check [here](https://github.com/ThatOneUnoriginal/DevForum-Modified/wiki/Variables) to learn how to access it if you don't know already)
2) Scroll Down Until You See ``Font Type`` or ``Heading Font Type``
3) Delete the Default "Arial" and Type the Font Name of your Choice

## Changing Fonts
### 1. System Fonts
> [!WARNING]
> This process for Android is very annoying and requires jumping through multiple hoops, if you don't want to deal with such, I'd recommend avoiding this method if you're using Android.
#### What Are They + Where to Find
System Fonts are either ``1) Fonts automatically downloaded by your Operating System`` or ``2) Fonts you've downloaded onto your device``. To see fonts that are downloaded on your system, go to;

**iOS/iPadOS:** 
1) Open ``Settings``
2) Select ``General``
3) Select ``Fonts``

**Android**<br>
The placement of the Font Style section will vary slightly depending on the launcher used, but it should be found in a section like ``Display`` or ``Personalization``. 

#### Installing Fonts
**iOS/iPadOS**
Use an application like [Adobe Creative Cloud](https://apps.apple.com/us/app/adobe-creative-cloud/id852473028?xs=1&xcust=1698682519943vjnz), [Font Diner](https://apps.apple.com/us/app/font-diner/id1480286620?xs=1), [AnyFont](https://apps.apple.com/us/app/anyfont/id821560738?xs=1) to install fonts onto your phone/tablet.

**Samsung (Android)**
1) Open up the ``Galaxy Store``
2) Go to the ``Apps`` section, Find `` Popular Categories`` then select ``Fonts``
3) Download a Font

**Android**<br>
Alternatively, you may need to download a app like ``#mono_`` or ``zFont`` to download fonts ontro Android. These apps should provide a step by step guide on how to properly use them, so I'll recommend you use that.

#### How to Import Fonts
1) Find the System Font you'd want to use and Remember its Name (ex: ``Comic Sans MS``)
2) Go to the Variables Section and Scroll Down to the ``Font Type` or ``Heading Font Type``` Variable.
3) Clear the Text in the Section and Replace it with the name of the Font. If you don't have "on change" enabled (is on default), click the "Save" button.

### 2. Importing Fonts
Alternatively, you can utilize ``@import`` to use a font without having to download to the local machine. An advantage of this over system fonts is that you wont need to download the font onto your machine, additionally, if you share it to other people , they wont need to install it. A disadvantage is that they will be overwritten whenever an update is made (Updates will always overwrite Local Edits.)  You'll also have to modify the source code yourself, albeit it shouldn't be too difficult.
#### How to Import Fonts
Depending on the service you're using to get the fonts from, you'll have to fetch a different link. Below is an example of  how the link should look like from a few vendors;

**Google Fonts:** https://<span></span>fonts.googleapis.com/css?family=<b>Font+Name</b> (ex: https://fonts.googleapis.com/css?family=Open+Sans)<br>
**CDN Fonts:** https://<span></span>fonts.cdnfonts.com/css/**font-name** (ex: https://fonts.cdnfonts.com/css/chalet-newyork)<br>
**Font Library:** https://<span></span>fontlibrary.org//face/**font-name** (ex: https://fontlibrary.org//face/archivo-narrow)<br>

Once you've grabbed this, click the extension and click the Pencil Icon, this'll open a new tab with the Source Code of the Stylus Theme. Scroll down until you see the ``@import`` for the Public Sans and Open Dyslexic fonts. Create a new like between this and ``:root``. Then, type ``@import url('[Link Here]');`` After you've done this, go to the Variables section, go to ``Font Type`` or ``Heading Font Type`` and swap the name with the one you're changing it to.

> [!NOTE]
> Whenever you update, Stylus will **overwrite** any local edits made to the Stylus theme, so if you have installed/inserted fonts through this method, save the imports you added somewhere else and add them back in once you've updated! Otherwise they wont appear.