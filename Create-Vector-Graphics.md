# How to Create Vector Graphics

In some situations, we need to draw a circle or rectangle in the game. It's not necessary to use `Bitmap`. In `pylash`, `Graphics` class is suitable for drawing them. `Graphics` object has a `list` object containing drawing commands, so it can save the vector graphics and draw them.

To use it, use the `graphics` property of `Sprite` or `Shape` objects. There is an example:

```python
layer = Sprite()
layer.graphics.beginFill()
layer.graphics.lineStyle(3, "red")
layer.graphics.drawRect(20, 30, 200, 100)
layer.graphics.endFill()
addChild(layer)
```

As the example shows, first you need to create a `Sprite` object, then use `graphics` property that is a `Graphics` object to add drawing command.

The first drawing command is `beginFill` method, which tell the `Graphics` object to be ready. The method can accept some paramters which is about the background color, they are:

| Name  | Default Value | Description          |
| ----- | ------------- | -------------------- |
| color | transparent   | the background color |
| alpha | 1             | the alpha of color   |

The second command: `lineStyle` method, is to set the style of border and accept parameters as well, here is table of the first three parameters:

| Name      | Default Value | Description           |
| --------- | ------------- | --------------------- |
| thickness | 1             | the thickness of line | 
| color     | black         | the line color        |
| alpha     | 1             | the alpha of color    |

The third command is `drawRect` method. It can tell `Graphics` object to draw a rectangle. Parameters are: start x, start y, width, height.

The last command: `endFill` method, which means having used all drawing commands that I want to use this time and attempting to save and show the graphics.

See the result of the code above:

![Image 1](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_demo_of_graphics1.png)


# Draw More Shapes

Run these code:

```python
from pylash.utils import init, addChild
from pylash.display import Sprite, Graphics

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

You may see 3 rectangles, 3 circles and 3 triangles showing in the window:

![Image 2](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_demo_of_graphics2.png)