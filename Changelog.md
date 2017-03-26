## Changelog

### version 1.5.0

*Release Date: 3/25/2017*

1. Added `Sprite.hitTestObject` method to test collision with other objects.
2. Added `Sprite.addShape` method to add a shape to `Sprite` objects for testing collision.
3. Added 'run.py', which is tool to run demo and examples. Try command `python run.py examples.example_name` to run an example while try command `python run.py demo.demo_name` to run a demo.
4. Added more demo. Check them in 'demo/' directory.

### version 1.4.2

*Release Date: 1/22/2017*

Bugfix: cannot load and play music on Ubuntu.

### version 1.4.1

*Release Date: 3/13/2016*

1. Added `DisplayObject.globalToLocal` method to get a point's position which is relative to the global coordinate.
2. Added `DisplayObject.localToGlobal` method to get a point's position which is relative to a display object's local coordinate.
3. Added `Matrix` class in `geom` module to create a matrix used for transforming coordinate.
4. Added `Transform` class in `geom` module and `DisplayObject.transform` method. With them, it's convenient to transform display objects arbitrarily.

### version 1.4.0

*Release Date: 2/7/2016*

1. Enhancement: you can set `width`&`height` property of `DisplayObject` to limit the size of display object.
2. Added `Sound` class in `media` module to play music.
3. Enhancement: using `LoadManage.load` method, you can load music.
4. Improvement: `LoadManage` used to use `threading.thread` class to create a thread, now it uses `QThread` class.

### version 1.3.3

*Release Date: 1/10/2016*

1. Added `LineEdit` class in `ui` module to create single-line input box.
2. Added `RankingSystem` class in `system` module, which connect server and send requests to add/get ranking.
3. Added `RankingServer` class in `net` module, which is a socket server used with `RankingSystem`.
4. Bugfix: cannot use `onComplete`&`onStart`&`onUpdate` property in `TweenLite`.

### version 1.3.2

*Release Date: 12/26/2015*

1. Added `ButtonSample` class in `ui` module, which is used for creating a very simple button. Generally speaking, it's used for testing.
2. Added `StageWebView` class in `media` module to show some webpages in game window.

### version 1.3.1

*Release Date: 11/21/2015*

1. Added `draw` method in `BitmapData` to draw a display object in `BitmapData` object.
2. Improvement: change drawing `QImage` object into drawing `QPixmap` object to make image rendering faster.
3. Added `setPixel`, `getPixel`, `setPixels`, `getPixels` method in `BitmapData` for pixel processing.
4. Added `lock`, `unlock` method in `BitmapData` for faster pixel processing when you process pixels many times at a time.
5. Added `Rectangle` class and `Point` class.
6. Bugfix: get wrong width/height of `Graphics` when using `moveTo` method and `lineTo` method.
7. Enhancement: support hex value when setting color.

### version 1.3.0

*Release Date: 11/8/2015*

1. Bugfix: some errors will be thrown when you give a `LinearGradientColor`/`RadialGradientColor`/`ConicalGradientColor` object to `Graphics.lineStyle` method as the second parameter.
2. Added `TweenLite` static class and `TweenLiteChild` class to create some easing animations.
3. Added `Easing` static class to provide many easing methods for `TweenLite` class.
4. Improvement: more detailed internal error hints.
5. Bugfix: cannot use `Button.removeState` method.

#### version 1.2.1

*Release Date: 11/1/2015*

1. Added `Shape` class to create vector graphics. It's lighter than `Sprite` when you just want to use vector graphics.
2. Enhancement: efficiency of mouse event.

#### version 1.2.0

*Release Date: 10/7/2015*

1. Added three classes: `LoadingSample1`, `LoadingSample2` and `LoadingSample3` for creating loading page.
2. Added `Button` class to create a simple button.
3. Added three classes: `LinearGradientColor`, `RadialGradientColor` and `ConicalGradientColor` in `display` module, which are used for creating gradient color.
4. Added `LoadManage.delay` static property to set duration before loading each resource.
5. Added `stage.useAntialiasing` static property for opening/closing antialiasing.
6. Bugfix: `onComplete` callback function in `LoadManage` will be called in the thread used for loading resources instead of the main thread.
7. Bugfix: `PyQt` will throw errors if `text` property of `TextField` is set to a value whose type is not `str`.
8. Added `DisplayObjectContainer.mouseShelter` property to set whether stop propagating mouse events to those `DisplayObjectContainer` objects that are sheltered by other objects.
9. Bugfix: `selfY` in mouse event callback is wrong.
10. Added `AnimationSet` class to control a set of animations.
11. Added two events: `MOUSE_OVER` and `MOUSE_OUT`.

#### version 1.1.0

*Release Date: 9/20/2015*

1. Improvement: changed and added some methods for `Graphics`.
2. Added some properties to set 'join style', 'cap style' and 'miter limit' for `Graphics`.

#### version 1.0.0 

*Release Date: 9/12/2015*

Initial release.