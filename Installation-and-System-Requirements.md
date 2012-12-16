PyGGI - Python Generated Graphical Interface - requires libwebkitgtk be installed prior to running.  It uses Python's ctypes to access the lib directly.  Currently, this is only supported on linux, and libwebkitgtk-3.0.so.0 must be present in your library path.  On Ubuntu to install the latest,  type 

```bash
% sudo apt-get install libwebkitgtk-3.0-0
```

On Windows see the [all-in-one-installer](http://opensourcepack.blogspot.com/2011/01/conservative-all-in-one-pygtk-installer.html) to install the webkit libraries.  This is an older version of webkit (it is only webkitgtk that we need here, and nothing to do with pygtk or older pywebkit implementation).  This does not come with the javascriptcore library, and therefore Ophidian scripting is currently not available on Windows.

PyGGI itself is available on PyPi and can be installed via easy_install or pip:

```bash
% sudo easy_install PyGGI
```

or equivalent on Windows. It is assumed that python 2.7 and Python setuptools are installed prior to any attempt to install PyGGI.
