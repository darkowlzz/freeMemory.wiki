Welcome to the freeMemory wiki!

freeMemory was inspired from an existing (don't remember the name), ancient add-on, which no longer worked on new Firefox. The idea was really cool. Providing the hidden memory operations features (in about:memory) easily accessible.

Development History
===================
(This section is added to explain the reasons behind various changes in the implementation from the beginning.)

At the early stages of development, the main concern of the development was to make this thing work. Due to this, the UI of the initial release was horrible. Widget + panel with ugly basic html buttons in it. In the succeeding versions the UI was improved with html divs and CSS love <3 .

freeMemory support for Firefox for Android was successfully made. This required splitting of existing modules and creation of new modules like [freememory.js](https://github.com/darkowlzz/freeMemory/blob/master/lib/freememory.js) and [mobile.js](https://github.com/darkowlzz/freeMemory/blob/master/lib/mobile.js). Initially, only Memory Minimization support was added in the browser app menu, FreeMemory.  

Porting to Mobile (in v0.92)
=================
To make freeMemory work in mobile, a few changes were made to the existing code base. This required moving the core memory operation methods from [panel.js](https://github.com/darkowlzz/freeMemory/blob/master/lib/panel.js) to an independent module, freememory.js. This made it easy to use the memory operation methods without importing panel and widget modules of SDK, which are not supported in fennec.

To get access to the app menu, a nativewindow module made by [canuckistani](https://github.com/canuckistani) [nativewindow.js](https://gist.github.com/canuckistani/4093972/) was used. This provides the NativeWindow object, which is only available to privileged code running in fennec.

The major thing to do while making an add-on work on desktop browser as well as mobile browser is to detect and disable loading of any unavailable modules. This is because not all the SDK modules are compatible with mobile browser. To solve this problem, `sdk/system/xul-app` module was used. xul-app provided the app details. This app details could be used to set which modules to load next. This code is available in [main.js](https://github.com/darkowlzz/freeMemory/blob/master/lib/main.js#L1-L9). Once the app is detected, the respective modules are loaded and everything works fine :)

More details on add-on development for mobile could be found [here](https://developer.mozilla.org/en-US/Add-ons/SDK/Tutorials/Mobile_development).

![freeMemory in Fennec](https://pbs.twimg.com/media/BmQxYu4CEAAa4Qp.png)

New Doorhanger (in v0.95)
===============
Now all the memory options have come to android in the doorhanger.

![freeMemory Doorhanger](http://i.imgur.com/OzUWo1z.png)

This was made by some modifications to canuckistani's [gist](https://gist.github.com/darkowlzz/8ca445b3e0fbe2210bbd#file-nativewindow-js-L18-L42).

More about doorhanger in fennec could be found in the official [MDN docs](https://developer.mozilla.org/en-US/Add-ons/Firefox_for_Android/API/NativeWindow/doorhanger).