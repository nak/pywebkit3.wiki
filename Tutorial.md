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
## Ophidian: Using Python to interact with the DOM
Ophidian is a technology that allows you to interact directly with the DOM without the need to write a single line of javascript.  Ophidian allows import of existing javascript symbols (e.g. the "$" operator of jQuery) into Python and wholly usable within the Python source code.   Ophidian also allows export of Python classes and object dervied from the Python JavascriptClass to be available to javascript as well.

In order to make the javascript environment available to Python, an instantiation of a `pyggi.javascript.ScriptEnv` must be made:

```python
...create webview ...

from pyggi.javascript import ScriptEnv
context = webview.get_main_frame().get_global_context()
env = ScriptEnv( context )

```
### Importing Javascript objects to Python
One can then use the `env` object created to import items from the javscript exceution layer:
```
env.get_jsobject( "full.path.name.to.jsobject", can_call = False)
```
The `get_jsobject` method takes the string name of the javascript object to be imported and the can_call attribute, which defaults to a value of False, is used to specify if the jsobject is callable. By default the `alert` javascript function is imported as `pyggi.javascript.alert` and the jQuery `$` operator, if detected, is available as `pyggi.javascript._` (the `_` operator) in Python.

### Example2: Importing Javascript Object into Python

In this example, a simple HTML file is loaded with a colored square.  The HTML file contains javascript that create a Color_Block class object with a method "set_color".  The python code is written to import this "color_block" object and in a thread, continually set the block to different colors until the window is closed.

The html look like:
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <title>Importing Javascript Elements into Python</title>
  </head>

  <body>
    <h1>Importing Javascript Elements into Python</h1>

    <div id='color_block_div' style="width:300px;height:200px; background-color:green">
      <!-- The colored block -->
    </div>
    <p>
      The above color block is being controlled via a javascript class object,
      accessed through Python
    </p>
   <script>
      /* Create a Color_Block class with a method to set the color of the above div element*/
     var Color_Block = function(){
         this.color_block_elem = document.getElementById("color_block_div");

         this.set_color = function( color ){  
           this.color_block_elem.style.backgroundColor = color;
         };
      };

      /* Create the instance */
      var color_block = new Color_Block();
   </script>

    <hr>
     
<!-- Created: Sun Dec 16 08:55:57 PST 2012 -->
<!-- hhmts start -->
Last modified: Sun Dec 16 11:20:19 PST 2012
<!-- hhmts end -->
  </body>
</html>
```

And the corresponding Python to display it is:

```Python
#!/usr/bin/env python
from pyggi.gtk3 import GtkWindow, GtkScrolledWindow
from pyggi import gtk3
from pyggi.webkit3 import WebKitWebView

#Create the GUI component stack
window = GtkWindow( gtk3.GTK_WINDOW_TOPLEVEL )
window.set_default_size( 1200, 800 )
window.set_title("Example2: Use Python to Manipulate a Javascript Element")
scrolled = GtkScrolledWindow( None, None )
window.add( scrolled )
webview = WebKitWebView()
scrolled.add( webview )

#open the example html in the view and show all components
import os.path
webview.open( os.path.join( os.path.dirname(os.path.abspath(__file__)),"example2.html" ))
window.show_all()


#setup the environment and get the javascript object
color_block = None
from pyggi.javascript import ScriptEnv
env = ScriptEnv( webview)
#must get the object only when javascript has been processed,
#so setup callback 
def import_element():
    global color_block
    color_block = env.get_jsobject( "color_block", can_call=False)
    assert(color_block)
webview.on_view_ready( import_element )

#set up a loop to continually increment the color
color = int("00FF00",16)
def update_color( increment ):
    global color
    global color_block
    hex_color = "#%0.6X"%color
    color_block.set_color( hex_color )
    color += increment + (increment/2)*256 + (increment/4)*256*256
    if color > int('FFFFFF',16):
        color = 0
    return False

import threading
class Thread(threading.Thread):

    def run(self):
        while self._active:
            #Must run actualy javascript manipulation in gtk main thread:
            gobject.idle_add( update_color, 20 )
            #we put this code in a real Python thread, to be able to
            #sleep here.  Doing this in the gtk main thread will hamper
            #the display of the GUI, locking any display updates out
            #during the sleep call
            import time
            time.sleep(0.2)
        
thread = Thread()
thread._active = True

from pyggi import gobject
#start the color update thread ONLY when view is ready:
webview.on_view_ready( thread.start )

def do_quit():
    thread._active = False
    gtk3.main_quit()
    
#on delete of window, exit:
window.connect( "delete-event", do_quit )

def main():
    gtk3.main()

if __name__ == "__main__":
    main()
```

### Example 3: Exporting from Python to Javascript

In this example, we implement the class and methods to update the color block in Python, and create the controller object via javasctript.  The html javascript is minimal:
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <title>Importing Javascript Elements into Python</title>
  </head>

  <body>
    <h1>Importing Javascript Elements into Python</h1>

    <div id='color_block_div' style="width:300px;height:200px; background-color:green">
      <!-- The colored block -->
    </div>
    <p>
      The above color block is being controlled via a javascript class object,
      accessed through Python
    </p>
   <script>
      /* Create a Color_Block from a python class and call a method to start 
      color updates*/
      var color_block = Color_Block.new_("color_block" , 19);
     document.setDivBgColor = function( elem, color){
         elem.style.backgroundColor = color;
      }
      color_block.start()
   </script>

    <hr>
     
<!-- Created: Sun Dec 16 08:55:57 PST 2012 -->
<!-- hhmts start -->
Last modified: Sun Dec 16 11:20:19 PST 2012
<!-- hhmts end -->
  </body>
</html>
```

The python looks like:
```python
#!/usr/bin/env python
from pyggi import gobject
from pyggi.gtk3 import GtkWindow, GtkScrolledWindow
from pyggi import gtk3
from pyggi.webkit3 import WebKitWebView

#Create the GUI component stack
window = GtkWindow( gtk3.GTK_WINDOW_TOPLEVEL )
window.set_default_size( 1200, 800 )
window.set_title("Example2: Use Python to Manipulate a Javascript Element")
scrolled = GtkScrolledWindow( None, None )
window.add( scrolled )
webview = WebKitWebView()
scrolled.add( webview )

#open the example html in the view and show all components
import os.path
webview.open( os.path.join( os.path.dirname(os.path.abspath(__file__)),"example3.html" ))
window.show_all()


from pyggi.javascript import JavascriptClass, ScriptEnv
from pyggi import javascript
import threading
active = True

class Color_Block( JavascriptClass , threading.Thread):
    """
    By inheriting from the JavscriptClass, any instance
    of this class are automatically available to javascript.
    Also, using the ScripEnv object, one can export the module
    containing any JavascriptClass's and any classes within that module
    or submodules will be exported to javascript.  In javscript,
    an object of type Color Block can be create, for example, by calling
    Color_Block.new_()
    """
    def __init__(self, env, color_increment):
        #Important to chain to superclasses
        JavascriptClass.__init__(self, env, "Color_Block")
        threading.Thread.__init__(self)
        self._increment = color_increment
        self._color = int("00FF00",16)
        self._color_block_div = None #must set this when env ready
        
    def set_color(self):
        if not self._color_block_div:
            import logging
            logging.error("DOCUMENT IS %s"%javascript.document.getElementById)
            self._color_block_div = javascript.document.getElementById("color_block_div")
            assert(self._color_block_div!=None)
        hex_color = "#%0.6X"%self._color
        #
        #
        # Setting properties like elem.style.backgrhoundColor = color
        # will NOT work at Python layer.  Javascript must process these
        # types of commands in a special manner
        #
        # So  we have to set up an explicit function to set color
        # Probably best, then, to use jQuery (see later examples)
        #
        #
        javascript.document.setDivBgColor(self._color_block_div , hex_color )
        self._color += self._increment + (self._increment/2)*256 + \
                       (self._increment/4)*256*256
        if self._color > int('FFFFFF',16):
            self._color = 0
        return False

    def run(self):
        global active
        while active:
            #Must run actualy javascript manipulation in gtk main thread:
            gobject.idle_add( self.set_color )
            #we put this code in a real Python thread, to be able to
            #sleep here.  Doing this in the gtk main thread will hamper
            #the display of the GUI, locking any display updates out
            #during the sleep call
            import time
            time.sleep(0.2)

#Make the class available to javascript:        
env = ScriptEnv( webview )
Color_Block.export_class( env, None)#global namespace

def do_quit():
    active = False
    gtk3.main_quit()
    
#on delete of window, exit:
window.connect( "delete-event", do_quit )

def main():
    gtk3.main()

if __name__ == "__main__":
    main()
```
### Example 4: Look ma, no Javascript!

This example uses only Python to manipulate the DOM. It also uses the jquery "$" operator (imported as "_" in Python), through the provided `pyggi.javascript.jquery` module.

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <title>Importing Javascript Elements into Python</title>
    <script type='text/javascript' src='http://code.jquery.com/jquery-1.8.3.min.js'></script>
  </head>

  <body>
    <h1>Importing Javascript Elements into Python</h1>

    <div id='color_block_div' style="width:300px;height:200px; background-color:green">
      <!-- The colored block -->
    </div>
    <p>
      The above color block is being controlled purely from Ophidian scripting, in Python.  No javascript written here, just leveraging the javascript written as part of the jquery lib inclusion!
    </p>
    <hr>
     
<!-- Created: Sun Dec 16 08:55:57 PST 2012 -->
<!-- hhmts start -->
Last modified: Sun Dec 16 15:56:27 PST 2012
<!-- hhmts end -->
  </body>
</html>
```
and here is the Python:
```
#!/usr/bin/env python
from pyggi import gobject
from pyggi.gtk3 import GtkWindow, GtkScrolledWindow
from pyggi import gtk3
from pyggi.webkit3 import WebKitWebView

#Create the GUI component stack
window = GtkWindow( gtk3.GTK_WINDOW_TOPLEVEL )
window.set_default_size( 1200, 800 )
window.set_title("Example2: Use Python to Manipulate a Javascript Element")
scrolled = GtkScrolledWindow( None, None )
window.add( scrolled )
webview = WebKitWebView()
scrolled.add( webview )

#open the example html in the view and show all components
import os.path
webview.open( os.path.join( os.path.dirname(os.path.abspath(__file__)),"example4.html" ))
window.show_all()


from pyggi.javascript import JavascriptClass, ScriptEnv
from pyggi import javascript
import threading
active = True

class Color_Block( JavascriptClass , threading.Thread):
    """
    By inheriting from the JavscriptClass, any instance
    of this class are automatically available to javascript.
    Also, using the ScripEnv object, one can export the module
    containing any JavascriptClass's and any classes within that module
    or submodules will be exported to javascript.  In javscript,
    an object of type Color Block can be create, for example, by calling
    Color_Block.new_()
    """
    def __init__(self, env, color_increment):
        #Important to chain to superclasses
        JavascriptClass.__init__(self, env, "Color_Block")
        threading.Thread.__init__(self)
        self._increment = color_increment
        self._color = int("00FF00",16)
        self._color_block_div = None #must set this when env ready
        
    def set_color(self):
        from pyggi.javascript.jquery import _
        hex_color = "#%0.6X"%self._color
        _('#color_block_div').css('background-color',hex_color)
        width = self._color/int('FFFF',16) + 100
        height = 456 - width
        _('#color_block_div').css('width', width)
        _('#color_block_div').css('height', height)
        self._color += self._increment + (self._increment/2)*256 + \
                       (self._increment/4)*256*256
        if self._color > int('FFFFFF',16):
            self._color = 0
        return False

    def run(self):
        global active
        while active:
            #Must run actualy javascript manipulation in gtk main thread:
            gobject.idle_add( self.set_color )
            #we put this code in a real Python thread, to be able to
            #sleep here.  Doing this in the gtk main thread will hamper
            #the display of the GUI, locking any display updates out
            #during the sleep call
            import time
            time.sleep(0.2)

#Make the class available to javascript:        
env = ScriptEnv( webview )
color_block = Color_Block( env , 19)
webview.on_view_ready( color_block.start )


def do_quit():
    active = False
    gtk3.main_quit()
    
#on delete of window, exit:
window.connect( "delete-event", do_quit )

def main():
    gtk3.main()

if __name__ == "__main__":
    main()
```