# 什么是Pylash

`Pylash`是一个`python`游戏引擎，它模仿了一些`flash`中的类和功能。我们使用`Python3`和GUI引擎`PyQt4`开发`pylash`。许多来自`flash`的类，例如：`Sprite`，`BitmapData`，`Bitmap`，`TextField`，`Loader`，`Graphics`都可以在`pylash`中被找到。

## 获取Pylash

**使用Git:**

在`Git Bash`输入以下命令来对`pylash`进行clone:

```bash
git clone git@github.com:yuehaowang/pylash_engine.git
```

**不使用Git:**

以下是下载该引擎的地址： 

[https://github.com/yuehaowang/pylash_engine/archive/master.zip](https://github.com/yuehaowang/pylash_engine/archive/master.zip)


## 在使用Pylash之前

由于`pylash`是基于`Python3`和`PyQt4`的，所以你需要首先安装它们。

**Python3可以在这里被找到：**

[https://www.python.org/](https://www.python.org/)

**PyQt4可以在这里被找到：**

[https://riverbankcomputing.com/software/pyqt/intro](https://riverbankcomputing.com/software/pyqt/intro)


# Pylash Modules

`Pylash`包有了一些功能不同的模块。 这里是关于它们的简介：

- **utils：** 在`utils`模块中包含了一些全局函数和变量。
- **display：** 在`display`模块中涵盖了许多基础显示类。
- **events:** `events`包含了一些关于事件的基础类。
- **text：** 含有一些和文本有关的类的模块。
- **system：** 含有一些复杂但是很有用的类和函数的模块。
- **ui：** 含有一些与用户界面有关的简易部件类的模块。
- **transitions：** 提供了用于创建缓动动画的类。
- **geom：** 提供了一些和几何相关的类，例如`Point`和`Rectangle`。
- **net：** 在这个模块中，包含了一些与网络相关的类。