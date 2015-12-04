MXCuBE is organized as a subset of several git submodules that are needed to run MXCuBE. 
In this page a sequence how to get software code, install dependencies and execute software is described.

## How to install and run MXCuBE with Qt4 graphics

MXCuBE has been tested with:
* Linux: Ubuntu 10, 12, 14 (with gnome and kde) and Centos
* Macos.

### Getting code from git

MXCuBE is organized in three submodules. To get whole code execute:

```git
git clone https://github.com/mxcube/mxcube.git mxcube-2
cd mxcube-2
git checkout <latest_tag>
git submodule init
git submodule update
```

### Python dependecies

* Python (>= 2.6)
* Qt4 and PyQt
* [louie (pydispatcher)](https://pypi.python.org/pypi/Louie/1.1)
* [gevent >= 1.0RC2](https://github.com/downloads/surfly/gevent/gevent-1.0rc2.tar.gz)
* [PyChooch](http://github.com/mxcube/pychooch)
* [PyMca](http://sourceforge.net/projects/pymca/)
* [jsonpickle](https://pypi.python.org/pypi/jsonpickle/0.7.0)
* scipy stack

If Debian system used then dependencies can be obtained with command:

```
sudo apt-get install python-qt4, python-gevent, python-louie, python-jsonpickle, python-numpy, python-scipy, python-matplotlib, python-suds, pymca 
```

### Running code
### GUI builder

## User manual
