We've looked at the libraries used to do this (e.g. [here](http://stackoverflow.com/questions/2264072/detect-a-finger-swipe-through-javascript-on-the-iphone-and-android/22643060#22643060)).

The gallery supports swipe out of the box if any of the following libraries is loaded

#### Supported:

##### Any jQuery swipe library with `swipeleft` and `swiperight` events, including:
* [jQuery Mobile](http://jquerymobile.com/)
* [jQuery detectSwipe](https://github.com/marcandre/detect_swipe)
* [jQuery Mobile events](https://github.com/benmajor/jQuery-Mobile-Events)

*Note*: These all require at least jQuery 1.8

##### Other (non-jQuery) libraries supported:
* [hammer](http://eightmedia.github.io/hammer.js/)

If any of these library is present, the navigation buttons are hidden and the `swipeleft` and `swiperight` events are used instead.

If you don't currently use any "touch" library, we recommend the shortest and simplest of the bunch: [jQuery detectSwipe](https://github.com/marcandre/detect_swipe).

#### Not supported:
* [jGestures](http://jgestures.codeplex.com/): should work in theory, but use with caution as [events used don't work well apparently](http://jgestures.codeplex.com/workitem/894)
* [TouchWipe](http://www.netcu.de/jquery-touchwipe-iphone-ipad-library): Good simple library, but doesn't use events. Use this [jQuery port](https://github.com/marcandre/detect_swipe) instead.
