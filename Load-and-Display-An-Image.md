# Import Modules

Display of an image is very similar to the display of a text, though the image to display requires resource loading.

We will use those classes and functions to display an image: `Bitmap` class, `BitmapData` class, `ImageLoader` class, `LoaderEvent` class, along with `init` function and `addChild` function. Import them at the beginning:

```python
from pylash.core import init, addChild
from pylash.loaders import ImageLoader, LoaderEvent
from pylash.display import Bitmap, BitmapData
```


# Usage of ImageLoader

See the code:

```python
loader = ImageLoader()
# start load './face.png'
loader.load("./face.png")
```

If you want to use the loaded image, access the `content` property of the `ImageLoader` object.

Since image loading is an asynchronous process, a callback function is needed when the image is loaded completely. The `addEventListener` method would be used:

```python
def listener(e):
	print("Image loaded.")
	# access loaded content of the loader by `e.currentTarget.content`
	# ...

# parameters: event type, callback
loader.addEventListener(LoaderEvent.COMPLETE, listener)
```

The `LoaderEvent` class is a static class which contains several event symbols, e.g. `LoaderEvent.COMPLETE` used here represents an event of the complete loading.


# BitmapData Class

The `BitmapData` class is like a container of the image data you loaded. See the code:

```python
bmpd = BitmapData(loader.content)
```

The constructor of `BitmapData` class accepts 5 parameters but only the first parameter is required. The last 4 parameters is: `x, y, width, height`, which control the display area of the image. The 4 parameters are explained in the picture below:

![BitmapData Properties](images/bitmapdata_properties.jpg)

*Note: This image is adopted from the [documentation of lufylegend.js](http://lufylegend.com/lufylegend/api).*


# Bitmap Class

An instance of the `Bitmap` class is a display object, which can be pushed into a display list and then be displayed on the game window. See the code:

```python
bmp = Bitmap(bmpd)
addChild(bmp)
```

The constructor of the `Bitmap` class receives an `BitmapData` instance. As the code given in the ["Hello World"](Let's-Hello-World), we use `addChild` function to push the display object into the global display list. Transformations and rendering effects of display objects can be performed on a `Bitmap` instance as well:

```python
bmp.x = 80
bmp.y = 100
bmp.rotation = -20
bmp.alpha = 0.8
```


# Complete Code

**Code:**

```python
from pylash.core import init, addChild
from pylash.loaders import ImageLoader, LoaderEvent
from pylash.display import Bitmap, BitmapData

def listener(e):
	bmpd = BitmapData(e.currentTarget.content)
	bmp = Bitmap(bmpd)
	addChild(bmp)

	bmp.x = 80
	bmp.y = 100
	bmp.rotation = -20
	bmp.alpha = 0.8

def main():
	loader = ImageLoader()
	loader.addEventListener(LoaderEvent.COMPLETE, listener)
	loader.load("./face.png")

init(30, "Display An Image", 800, 600, main)
```

**Result:**

![Result](images/display_an_image.png)