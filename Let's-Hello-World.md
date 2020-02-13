# Import Modules

To show a text, we need to instantiate `TextField` class. Suppose you have installed *pylash*, create a 'hello_world.py' file. If you have not installed *pylash*, please refer to related instructions in [Overview](Overview-of-Pylash). Then type the code below into the 'hello_world.py' file in order to import essential modules:

```python
from pylash.core import init, addChild
from pylash.display import TextField
```


# Usage of TextField

Read the code with comments below to have a first impression of `TextField`:

```python
txt = TextField()
# set the content of the text field
txt.text = "Hello World"
# set color of text
txt.textColor = "red"
# set position
txt.x = 50
txt.y = 100
# set size
txt.size = 50
# add text field into the global display list
addChild(txt)
```

Notice `addChild` function, this is a function designed for appending a display object into the global display list such that the added object can be displayed.


# Initialize the Window

In addition to the code above, you need to initialize a window via using `init` function. Without a game window, nothing will be displayed:

```python
# parameters: refreshing speed, window title, window width, window height, callback
init(30, "Hello World", 800, 600, main)
```

The `refreshing speed` in parameters decides repainting rate of the game window. The `callback` will be invoked after the window has been initialized. In another word, `callback` is the entrance of the program. 


# Complete Code

**Code:**

```python
from pylash.core import init, addChild
from pylash.display import TextField

def main():
	txt = TextField()
	# set the content of the text field
	txt.text = "Hello World"
	# set color of text
	txt.textColor = "red"
	# set position
	txt.x = 50
	txt.y = 100
	# set size
	txt.size = 50
	# add text field into the global display list
	addChild(txt)

# parameters: refreshing speed, window title, window width, window height, callback
init(30, "Hello World", 800, 600, main)
```

**Result:**

![Image 1](images/hello_world.png)