We've looked at the libraries used to do this (e.g. [here](http://stackoverflow.com/questions/2264072/detect-a-finger-swipe-through-javascript-on-the-iphone-and-android/22643060#22643060)).

The gallery supports swipe out of the box if any of the following libraries is loaded

#### Supported:
* [jQuery Mobile](http://jquerymobile.com/)
* [hammer](http://eightmedia.github.io/hammer.js/)
* [detectSwipe](https://github.com/marcandre/detect_swipe)
* [jQuery Mobile events](https://github.com/benmajor/jQuery-Mobile-Events)

If any of these library is present, the navigation buttons are hidden and the `swipeleft` and `swiperight` events are used instead.

If you don't currently use any "touch" library, we recommend `hammer` if you need complex gestures, or else `detectSwipe` is the shortest and simplest of the bunch.

#### Not supported:
* jGestures: swipe right and left [reported not working](http://jgestures.codeplex.com/workitem/894)
* [TouchWipe](http://www.netcu.de/jquery-touchwipe-iphone-ipad-library): Good library, but doesn't use events. Use this [jQuery port](https://github.com/marcandre/detect_swipe) instead.
