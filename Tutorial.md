PyGGI is,  with few exceptions, faithful to the API provided via the associated C interface in [GTK+](http://developer.gnome.org/gtk3/stable/) and [WebkitGTK+](http://webkitgtk.org/reference/webkitgtk/stable/index.html) Reference Manuals.  The binding is placed in a Python class context following basic rules.  For example, the C interface

```C
const gchar *       webkit_web_view_get_title           (WebKitWebView *web_view);
```

Translates to the Python definition

```python
class WebkitWebview(...):

   def get_title( self ):
       ...
       return python_string_value_for_title

```
Notice that the first argument in the C declaration, web_view of type WebKitWebView is mapped to the self parameter, and the type is mapped, of course, to the Python class of the same name.  For any method specified for the WebKitWebView class, if the first element is not of type WebKitWebView*, it is assumed to be `@staticmethod` in Python.  Finally, the namespace prefix webkit_web_view_ is removed in python to reduce the method name to simply `get_title`.

Any parameter or return type is mapped either to a basic Python type (a C int is mapped to a Python integer value, e.g.), or to a Python class that maps to a C-style class such as WebKitWebView in the above example.

There are three special function worth mentioning.

```python
gtk3.main()
```

is the gtk_main() loop familiar to GTK programmers in C.  

```python
gtk3.main_quit()
```

quits the main loop, and

```python
gobject.idle_add( func, arg1, arg2, ...)
```

is the familiar GTK gobject_idle_add that makes a callback to func within the GTK main loop.  This follows the GTK thread model, and the reader should refer to the GTK documentation for the threading model used in GTK.  When invoked within the GTK main loop, the Python callback will be invoked as `func(args1,arg2,...)`.

## Example Code
This section provides a few coding examples of how to use the PyGGI modules.  

_Example 1:_ Loading of a webpage.   The code below shows a simple script that creates a web view that loads a specified URL.
```python
#!/usr/bin/env python
from pyggi.gtk3 import GtkWindow, GtkScrolledWindow
from pyggi import gtk3
from pyggi.webkit3 import WebKitWebView

window = GtkWindow( gtk3.GTK_WINDOW_TOPLEVEL )
window.set_default_size( 1200, 800 )
window.set_title("Example1: Load a Web Page")
scrolled = GtkScrolledWindow( None, None )
window.add( scrolled )
webview = WebKitWebView()
scrolled.add( webview )

webview.open( "http://www.python.org" )

window.show_all()
window.connect( "delete-event", gtk3.main_quit )

def main():
    gtk3.main()

if __name__ == "__main__":
    main()
```


  