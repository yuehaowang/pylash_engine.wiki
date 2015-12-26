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

The result:

![Image 1](http://images.cnblogs.com/cnblogs_com/yorhom/731449/o_demo_of_graphics1.png)