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

AAM Support
===========
Yes, it's here. about-addons-memory(AAM) addon support is finally here. For the initial version, a panel option has been added which suggests users to install AAM. Once it's installed, the panel option changes to `about:addons-memory` which opens the AAM page in a new tab. This has been implemented on desktop only at the moment.

![AAM support in desktop](https://31.media.tumblr.com/71d4ddafec70f4e58717073130b9086e/tumblr_inline_n5ii9nbQn61ra4r88.png)

Most of the code was modified in lib/panel.js and data/freememory-script.js like adding new list in the panel html doc and listening to clicks on the option. To find out if AAM is installed in the browser or not, [AddonManager.jsm](https://developer.mozilla.org/en-US/Add-ons/Add-on_Manager) was used. There is a post on [addons blog](https://blog.mozilla.org/addons/2012/02/16/using-jsm-modules-in-the-sdk/) which shows an example using the same. I created a [gist](https://gist.github.com/darkowlzz/198b9f2fa551f5ba9b01) while testing, which finds out if an addon is installed using `getAddonById` method of the `AddonManager`.

Some special cases dealt with these addon detecting were:
1. Is the add-on installed?
2. Is the add-on enabled or disabled?

These cases have been taken care by the code in panel.js. Depending on the state of AAM addon, the panel option changes. For this, a check was added in panel's `onShow` property. Whenever the panel's `show` event occurs, a check is performed to find out the state of AAM and depending on it's current state the panel option changes.