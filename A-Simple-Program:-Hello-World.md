# Import Modules

To show a text, we need `TextField` class. First, copy 'pylash' directory in 'pylash_engine' directory gotten by downloading and unzipping to your project directory. Second, create a `hello_world.py` file. Then input the code in the `hello_world.py` file to import the necessary modules:

```python
from pylash.utils import init, addChild
from pylash.text import TextField
```


# How to Use TextField

Read the code to have a first impression of `TextField`:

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
# add text field into display list
addChild(txt)
```

Notice `addChild` function, this is a function used for putting a display object into display list in order to  display the display object.


# Initialize the Window

If you run the code I gave above, nothing will be showed, because you need to initialize the window first using `init` function:

```python
# parameters: refreshing speed, window title, window width, window height, callback
init(30, "Hello World", 800, 600, main)
```

The `refreshing speed` in parameters decides fluency of the game. And `callback` will be called after the window has been initialized, in fact, callback is the entrance of the porgram. 


# All Code

**Code:**

```python
from pylash.utils import init, addChild
from pylash.text import TextField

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
	# add text field into display list
	addChild(txt)

# parameters: refreshing speed, window title, window width, window height, callback
init(30, "Hello World", 800, 600, main)
```

**Result:**

![Image 1](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_demo_of_hello_world.png)