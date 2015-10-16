# Import Modules

Showing an image is similar to showing a text: we need to import some necessary modules first. We will use many classes if we want to show an image: `Bitmap`, `Loader`, `BitmapData`. They are all in `display` module. Besides, `init` function and `addChild` function is also most necessary. So import them:

```python
from pylash.utils import init, addChild
from pylash.display import Bitmap, Loader, BitmapData
```


# Usage of Loader

See codes first:

```python
loader = Loader()
# start load './face.png'
loader.load("./face.png")
```

If you want to use the image you loaded, please use `content` property of Loader object.

If you want to call a function when the image is loaded completely, `addEventListener` method will be used:

```python
def listener(e):
	# some things to do
	pass

# parameters: event type, callback
loader.addEventListener(Event.COMPLETE, listener)
```

`Event` class is used in the codes above. We need to import it from `events` module:

```python
from pylash.events import Event
```

`Event.COMPLETE` is a symbol that some thing is complete.


# BitmapData Class

`BitmapData` class is like a container of the image data you loaded. See codes:

```python
bmpd = BitmapData(loader.content)
```

`BitmapData` class accepts 5 parameters but only the first parameter is essential. The last 4 parameters is: x, y, width, height, whose meanings are shown in this picture below:

![Image 1](http://lufylegend.com/lufylegend_blog_img/jpg/81.jpg)


# Bitmap Class

A instance of `Bitmap` is a display object which can be pushed into display list in order to be displayed. See codes:

```python
bmp = Bitmap(bmpd)
addChild(bmp)
```

As the codes in "Hello World" demo, before a display object is created, we use `addChild` function to push it into display list. And some styles of display objects can be set in `Bitmap` as well:

```python
bmp.x = 80
bmp.y = 100
bmp.rotation = -20
bmp.alpha = 0.8
```


# All Codes

**Codes:**

```python
from pylash.utils import init, addChild
from pylash.display import Bitmap, Loader, BitmapData

def main():
	loader = Loader()
	loader.load("./face.png")

	bmpd = BitmapData(loader.content)
	bmp = Bitmap(bmpd)
	addChild(bmp)

	bmp.x = 80
	bmp.y = 100
	bmp.rotation = -20
	bmp.alpha = 0.8

init(30, "Display An Image", 800, 600, main)
```

**Result:**

![Image 2](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_demo_of_display_an_image.png)