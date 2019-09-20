If the user wishes to do a manual compile and "installation" of radcommlink without using QtCreator, please consider the following:

This is a Qt project, so a working installation of Qt libraries is required, along with the Qt tools like qmake, which produces a Makefile compatible with GNU make.

Thus, for a Linux system, consider installing:

```sudo apt install qt5-default qtbase5-dev-tools qt5-qmake qt5serialport5 qt5network5```

If you do not yet have a working build system in place:

```sudo apt install build-essential```

```which qmake```
should return the path to the qmake which is currently in the path.

If qmake is not found, ensure that the path to "qmake" is in the PATH environment variable.  With a package install of qt5-qmake, the qmake executable should be found in /usr/bin/qmake.  If not, amend your PATH to include it.  

Test qmake:

```qmake -v``` could return:

> qmake: could not find a Qt installation of ''

The user must amend the system PATH environment variable to include the path to the chosen Qt instance of the architecture being compiled FOR.  Strongly consider 

EXAMPLE for 64-bit Linux

```export PATH=/home/guitarpicva/Qt/5.12.3/gcc_64/bin:$PATH```

qmake -v NOW returns:

> QMake version 3.1
> Using Qt version 5.12.3 in /home/guitarpicva/Qt/5.12.3/gcc_64/lib

Navigate to the directory holding the radcommlink source files.

```#cd ~/src/radcommlink```

```
#qmake
#make
```
If all goes as planned, the radcommlink executable will be located in the source folder and may be copied to the folder of choice.

Alternately, a simple shell script may be created to avoid the above trudgery and to do a shadow build.

```
#!/bin/bash
# make_radcommlink.sh
# go to the shadow build folder
mkdir ~/build/radcommlink
cd ~/build/radcommlink
# optional parameter of the word 'clean' will perform a clean before the build
if [[ $1 = "clean" ]] 
then
	make clean
fi
# ensure output folder is there
mkdir ~/radcommlink
~/Qt/5.12.3/gcc_64/bin/qmake ~/src/radcommlink/radcommlink.pro
make -j2 && cp radcommlink ~/radcommlink/

```

