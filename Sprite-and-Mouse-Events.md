# Sprite Class

Before then, we have displayed a text and an image on the game window. They are basic display objects making up our games. Some scenarios may need combinations of diverse display objects, e.g. a button object is composed of a label and a background, which are instances of `TextField` and `Bitmap`, repectively. In this scenario, in addition to their own transformations and rendering effects, these instances need to work together, e.g. keep their relative positions and react to mouse click events. Games always consist of many different and complex combinations of various display objects. Therefore, we need manager-like objects which is able to contain different child display objects and provide interfaces making them easy to work together as well as have their own transformations and rendering effects.

The `Sprite` class is such class and its instances are display objects. Differently, `Sprite` objects does not present any rendering but only has a display list that any display object can be pushed into as a child. Previously, the text object and the bitmap object are added to the global display list via the `addChild` function. These objects can be also added to a display list of a `Sprite` object via the `Sprite.addChild` method. If you are still confused about the motivation of designing the `Sprite` class, you can regard `Sprite` objects as layers.

> Display list: a list containing display objects. During the repainting, each display list will be traversed and every visited child display object will be rendered. Similarly to traversal of a tree structure, if the child object is a `Sprite` object, the traversal will be performed on the display list of the child `Sprite` object like traversal of sub-trees. The `addChild` function or `Sprite.addChild` method will append a display object to the end of the display list.

Here is an intuitive example showing the use of the `Sprite` class:

> In certain games, there are three main elements: characters, scenes and buttons. Scenes are supposed to be at the bottom, buttons are at the top, and characters are between them, like this:
>
> ![Sprite Layers](images/sprite_layers.png)
>
> Any time we add a new character, we need to keep the new character between buttons and scenes. To achieve this, we can instantiate the `Sprite` class to create display containers for those different types of game elements. Each `Sprite` object is like a layer and if we guarantee the layers' displaying order, display objects can be rendered in the expected order.

The usage of `Sprite`:

```python
layer = Sprite()
addChild(layer)
```

Then we add a text to the 'layer' by calling the `Sprite.addChild` method:

```python
txt = TextField()
txt.text = "Test"
layer.addChild(txt)
```

If you apply a transformation to a `Sprite` object, the children in the `Sprite` object will also apply the transformation. Transformations have additivity, e.g. if a child object's `x` property is 40 and the parent `Sprite` object's `x` property is 100 (suppose the parent is added to the global display list), the child's position in the x direction relative to the game window is 140.


# Mouse Event

 `Sprite` objects are able to listen to mouse events. The code below illustrates the usage of mouse events:

```python
# mouse down event
layer.addEventListener(MouseEvent.MOUSE_DOWN, onMouseDown)
# mouse up event
layer.addEventListener(MouseEvent.MOUSE_UP, onMouseUp)
# mouse move event
layer.addEventListener(MouseEvent.MOUSE_MOVE, onMouseMove)
```

The static `MouseEvent` class is defined in the `events` module. 
We are not unfamiliar with the `addEventListener` method which is mentioned in [Load and Display An Image](Load-and-Display-An-Image). The listener of `addEventListener` will be invoked when the listening event is dispatched. The listener will receive a parameter which stores attached event data, e.g. the mouse position.


# Complete Code

**Code:**

```python
from pylash.utils import init, addChild
from pylash.display import Sprite, TextField
from pylash.events import MouseEvent

def main():
	layer = Sprite()
	layer.scaleX = 3
	addChild(layer)

	txt = TextField()
	txt.text = "Test"
	txt.textColor = "red"
	txt.x = 50
	txt.y = 100
	txt.size = 50
	layer.addChild(txt)

	# mouse down event
	layer.addEventListener(MouseEvent.MOUSE_DOWN, onMouseDown)
	# mouse up event
	layer.addEventListener(MouseEvent.MOUSE_UP, onMouseUp)
	# mouse move event
	layer.addEventListener(MouseEvent.MOUSE_MOVE, onMouseMove)

def onMouseDown(e):
	print("mouse down", e.offsetX, e.offsetY)

def onMouseUp(e):
	print("mouse up", e.selfX, e.selfY)

def onMouseMove(e):
	print("mouse move", e.target, e.currentTarget)

init(30, "Sprite and Mouse Event", 800, 600, main)
```

**Result:**

![Result](images/sprite_and_mouse_events.png)
