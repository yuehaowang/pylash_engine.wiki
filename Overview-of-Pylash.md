# What's Pylash

`Pylash` is a game engine for `python`. We develop `pylash` in `python3` and the GUI engine of `pylash` is `PyQt4`. With `pylash` engine, you could create games in a simple way.


## License: MIT License

We use [MIT License](http://en.wikipedia.org/wiki/MIT_License), which is a kind of free and friendly license. Also of note, you should follow the license of `PyQt4` as well, because `pylash` is based on it.


## Why Pylash

`Pylash` is intended for creating games in a simple way. Some leading benefits making `pylash` outstand are listed below:

1. Cross-platform. No matter which computer OS you choose, if `python3` and `PyQt4` are both available on it, `pylash` is available as well.
2. Powerful. `Pylash` provides plenty of useful classes which almost come from `ActionScript 3`, a script language for `flash`. As we all know, `flash` is a good tool for creating games and animations. Therefore, `Pylash` takes in some of its advantages aiming to make creating game in `pylash` as easy as `flash`.
3. Easy-to-get. It's really easy to install and configure `pylash` because you don't need to follow many complex steps if you want to install it. Just install `python3` and `PyQt4` in advance and all preparations are done. Without any configurations but only to download source files and copy them into your project directory, it's already available to use `pylash` in your project. (P.S. You may have trouble installing and configuring `PyQt4`. However, don't be worried, for there are many tutorials on the Internet to tell you how to get it done.)

With every plus there must be a minus, `pylash` remains improved and enhanced. `Pylash` is not designed for creating commercial products because it is not run by a team or a company. But `pylash` will be a good helper for those who are freshmen in developing game and who dream of creating their own games.


# Before Using Pylash

For `pylash` is based on `Python3` and `PyQt4`, you need to install them first.

**Python3 will be found here:**

[https://www.python.org/](https://www.python.org/)

**PyQt4 will be found here:**

[https://riverbankcomputing.com/software/pyqt/intro](https://riverbankcomputing.com/software/pyqt/intro)

It might be tough for somebody to install `PyQt4`. Luckily, some practical tutorials are found on the Internet and are listed below:

- [Installing PyQt on Mac OS X](https://pythonschool.net/pyqt/installing-pyqt-on-mac-os-x/)
- [Installing PyQt on Windows](https://pythonschool.net/pyqt/installing-pyqt-on-windows/)
- [Tips on Installing PyQt4 on Ubuntu](https://github.com/yuehaowang/pylash_engine/wiki/Tips-on-Installing-PyQt4-on-Ubuntu)


# Get Pylash

**With Git:**

Input this command in `Git Bash` to clone `pylash`:

```bash
git clone git@github.com:yuehaowang/pylash_engine.git
```

**Without Git:**

The url to download the engine is: 

[https://github.com/yuehaowang/pylash_engine/archive/master.zip](https://github.com/yuehaowang/pylash_engine/archive/master.zip)


# Pylash Modules

`Pylash` has some modules to do their own works. Here are brief introductions about them:

- **utils:** Some global functions and variables are contained in `utils` module.
- **display:** Most of basic display classes are in `display` module.
- **events:** The `events` module contains basic event classes.
- **text:** A module with some classes about text (display, format, align, etc).
- **system:** A module with some complex but useful classes and functions.
- **ui:** A module with some simple widgets of user interface.
- **transitions:** Provide some classes for creating easing animation.
- **geom:** Provide some classes about geometry, such as `Point` and `Rectangle`.
- **net:** Some classes related to Network are contained in this module.
- **media:** This module is intended for using multimedia, such as `StageWebView` class for showing webpages, `Sound` class for playing music.
