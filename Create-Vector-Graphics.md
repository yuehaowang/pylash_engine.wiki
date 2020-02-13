# Create Vector Graphics

Vector graphics are also very common and utility game display elements, in addition to texts and images. In some scenarios, we need to draw circles and rectangles in the game. The `Graphics` class is designed for these drawing purposes. A `Graphics` object has a `list` object storing drawing commands. During repainting of the game window, each drawing command will be executed and then vector graphics will be displayed.

The `graphics` properties of `Sprite` and `Shape` objects are `Graphics` objects instantiated with the creation of `Sprite` or `Shape` objects. A feasible approach to drawing vector graphics on a `Sprite` or `Shape` object is to utilize this property. Here is an example:

```python
layer = Sprite()
layer.graphics.beginFill()
layer.graphics.lineStyle(3, "red")
layer.graphics.drawRect(20, 30, 200, 100)
layer.graphics.endFill()
addChild(layer)
```

The first drawing command is `beginFill`, which tells the `Graphics` object to begin drawing. The `beginFill` method receives two paramters, which describe the filling color of the drawing shapes:

| Name  | Default Value | Description          |
| ----- | ------------- | -------------------- |
| color | transparent   | the background color |
| alpha | 1             | the alpha of color   |

The second command `lineStyle` sets styles of the shape border. The first three parameters of `lineStyle` are:

| Name      | Default Value | Description           |
| --------- | ------------- | --------------------- |
| thickness | 1             | the thickness of line | 
| color     | black         | the line color        |
| alpha     | 1             | the alpha of color    |

The third command is `drawRect`. It tells the `Graphics` object to draw a rectangle path. Parameters are `start x, start y, width, height`.

The last command `endFill` tells the `Graphics` object to execute all drawing commands with styles set by `beginFill` and `lineStyle`.

See the result of the code above:

![Graphics Rectangle](images/graphics_rectangle.png)


# More Shapes

Run the code:

```python
from pylash.core import init, addChild
from pylash.display import Sprite

def main():
	layer = Sprite()
	layer.x = layer.y = 50
	addChild(layer)

	layer.graphics.beginFill()
	layer.graphics.lineStyle(5, "green", 0.2)
	layer.graphics.drawRect(0, 0, 150, 150)
	layer.graphics.endFill()

	layer.graphics.beginFill()
	layer.graphics.lineStyle(5, "green", 0.8)
	layer.graphics.drawRect(200, 0, 150, 150)
	layer.graphics.endFill()

	layer.graphics.beginFill("lightgreen")
	layer.graphics.lineStyle(5, "green", 0.5)
	layer.graphics.drawRect(400, 0, 150, 150)
	layer.graphics.endFill()


	layer.graphics.beginFill()
	layer.graphics.lineStyle(5, "green", 0.2)
	layer.graphics.drawCircle(75, 275, 75)
	layer.graphics.endFill()

	layer.graphics.beginFill()
	layer.graphics.lineStyle(5, "green", 0.8)
	layer.graphics.drawCircle(275, 275, 75)
	layer.graphics.endFill()

	layer.graphics.beginFill("lightgreen")
	layer.graphics.lineStyle(5, "green", 0.5)
	layer.graphics.drawCircle(475, 275, 75)
	layer.graphics.endFill()


	layer.graphics.beginFill()
	layer.graphics.lineStyle(5, "green", 0.2)
	layer.graphics.moveTo(0, 498)
	layer.graphics.lineTo(75, 400)
	layer.graphics.lineTo(150, 498)
	layer.graphics.lineTo(0, 498)
	layer.graphics.endFill()

	layer.graphics.beginFill()
	layer.graphics.lineStyle(5, "green", 0.8)
	layer.graphics.moveTo(200, 498)
	layer.graphics.lineTo(275, 400)
	layer.graphics.lineTo(350, 498)
	layer.graphics.lineTo(200, 498)
	layer.graphics.endFill()

	layer.graphics.beginFill("lightgreen")
	layer.graphics.lineStyle(5, "green", 0.5)
	layer.graphics.moveTo(400, 498)
	layer.graphics.lineTo(475, 400)
	layer.graphics.lineTo(550, 498)
	layer.graphics.lineTo(400, 498)
	layer.graphics.endFill()

init(1000 / 60, "Graphics demo", 700, 600, main)
```

You will see 3 rectangles, 3 circles and 3 triangles displayed on the window:

![More Shapes](images/graphics_more_shapes.png)