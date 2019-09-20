If the user wishes to do a manual compile and "installation" of radcommlink, please consider the following:

This is a Qt project, so a working installation of Qt libraries is required, along with the Qt tools like qmake, which produces a Makefile compatible with GNU make.

Thus, for a Linux system, consider installing:
sudo apt install qt5-default qtbase5-dev-tools qt5-qmake qt5serialport5 qt5network5

If you do not yet have a working build system in place:
sudo apt install build-essential
