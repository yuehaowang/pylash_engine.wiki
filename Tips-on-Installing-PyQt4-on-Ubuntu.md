As `pylash` is based on `PyQt4`, so if you are a Ubuntu user and have difficulty installing `PyQt4` on your system, this page will offer you a feasible reference.


# Install PyQt4
First, to install `PyQt4`, try this command below:
```bash
sudo apt-get install python3-pyqt4
```
Also of note, we need to install `python3-pyqt4` instead of `python-pyqt4`, because `pylash` are merely available for `python3` and if you try the latter one, you'll get `PyQt4` for `python2`.

# Install Phonon
If you are willing to play sound by `pylash`, `pyqt-phonon` module is required. Try this command:
```bash
sudo apt-get install python3-pyqt4.phonon
```

Now everything for preparation may have been done, try running some examples of `pylash` to see whether `PyQt4` and `pyqt-phonon` works.

