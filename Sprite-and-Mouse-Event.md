# Sprite Class

`Sprite` class is in `display` module. All display objects can be put into a `Sprite` object. With `Sprite`, it's easier to manage the display objects. Here is a example to show a use of `Sprite` class:
In a game, there are many characters, scenes and buttons. Scenes are at the bottom, buttons are at the top, and characters are between them, like this:

![Image 1](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_example_of_sprite.png)

If we want to achieve this effect, we must use `Sprite` to create different layers. So a `Sprite` object is like a layer. 

The codes about `Sprite` are:

```python
layer = Sprite()
addChild(layer)
```

Anything cannot be seen if you run these codes. In fact, Sprite is not visual. If you add some display objects into a 'Sprite' object, these display objects will be displayed as usual. In `Sprite`, there is a display list. Display objects will be put into the list by using `addChild` method:

```python
txt = TextField()
txt.text = "Test"
layer.addChild(txt)
```

If you set styles of a `Sprite` object, the children in the object will change their styles too. Changes are relative: if a children object's `x` property is 40 and the parent `Sprite` object's `x` property is 100, the position in the x direction you see is 140.


# Mouse Event

`Bitmap` and `TextField` objects cannot be added mouse event, but `Sprite` can be added. To use mouse event, write these codes:

```python
# mouse down event
layer.addEventListener(MouseEvent.MOUSE_DOWN, onMouseDown)
# mouse up event
layer.addEventListener(MouseEvent.MOUSE_UP, onMouseUp)
# mouse move event
layer.addEventListener(MouseEvent.MOUSE_MOVE, onMouseMove)
```

`MouseEvent` class is in `events` module like `Event` class. 
We are not familiar with `addEventListener` functions which we missed in [Load and Display An Image](https://github.com/yuehaowang/pylash_engine/wiki/Load-and-Display-An-Image). The `callback` of `addEventListener` will be called if the event is dispatched and it must accept a parameter which saved some data in the event.


# All Codes

**Codes:**

```python
from pylash.utils import init, addChild
from pylash.display import Sprite
from pylash.text import TextField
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

![Image 2](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_demo_of_sprite_and_mouse_event.png)
