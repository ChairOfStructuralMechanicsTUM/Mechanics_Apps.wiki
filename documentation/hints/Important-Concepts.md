[Template App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Template_App
[Dummy App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Dummy



## Dummy App and Template App
You wonder about the differences between the [Dummy App] and the [Template App]?

If you have already visited the [Creating Apps](Creating-Apps) page you have stumbled across the [Template App].
This app should a provide an easy start for creating new apps by just copying the app, deleting files you don't need and using objects like buttons, sliders and figures without having to search all pieces over different codes.

The intent of the [Dummy App] is to show you some features which might come in handy for your apps.
Additionally it should provide a framework where you can try out different ideas and understand the code as a beginner faster by having included detailed comments.


## ColumnDataSources and Pythons Caching System
As mentioned in the animation example of the [Dummy App], it is important to keep in mind why or how to use ColumnDataSources.

### Why ColumnDataSources?
The difference to just writing the data needed into a standard Python dictionary is, that the `ColumnDataSource` object implements more functionalities that are especially important when presenting data in figures. Using the sources, new data updates the figures efficiently. <br>
Usually you only have to plot any object only **once** in your code and let the ColumnDataSources update them for you. Otherwise, your animation will slow down drastically if you keep plotting objects directly using for example `figure.line(...)` in a callback function instead of just updating the line data in this callback function.

**BAD** - do not use this!
```python
def callback_fun():
    x_end_new = ... # some calculations
    fig.line(x=[1,x_end_new], y=[1,1]) # update and new plot at the same time
```

**GOOD** - use ColumnDataSources to efficiently update your plots!
```python
cds_line = ColumnDataSource(data=dict(x=[1,5], y=[1,1]))

def callback_fun():
    x_end_new = ... # some calculations
    cds_line.data = dict(x=[1,x_end_new], y=[1,1]))  # update as many times you want

fig.line(x='x', y='y', source=cds_line) # plot only once
```

### What about the Caching?
The apps have to run after refreshing the page. Otherwise one would have to restarte the server a lot which is not user friendly.

Look at the following examples and also try to code them to understand the idea:

#### BAD Example - do not use this!

helper_file.py
```python
# define all ColumnDataSources here 
from bokeh.models import ColumnDataSources

cds1 = ColumnDataSources(data=dict(x=[1], y=[1]))
cds2 = ColumnDataSources(data=dict(x=[2], y=[2]))
#...
```

main.py
```python
from bokeh.models import ColumnDataSources
from helper_file import cds1, cds2 #, ...

def callback_fun():
    cds1.data = dict(x=[42], y=[42]))
    #...
``` 
When refreshing the page, you will encounter errors the page won't load! <br>
This happens due to Pythons internal chaching. The old variables have not been destroyed!


#### GOOD Example - use this approach!

helper_file.py
```python
# use classes and define corresponding ColumnDataSources inside the class
from bokeh.models import ColumnDataSources

class MyClass():
    __init__(self):
    self.cds1 = ColumnDataSources(data=dict(x=[1], y=[1]))
    #...
```

main.py
```python
from helper_file import MyClass

def callback_fun():
    new_obj.cds1.data = dict(x=[42], y=[42]))
    #...

new_obj = MyClass()
``` 
When refreshing the page, the app will load again with all initial settings as if you open it for the first time. <br>
This happens due to Pythons internal chaching. The old variables have not been destroyed!

However, regarding the coding style itself, rather manipulate the ColumnDataSources of a class by providing dedicated class methods to it, rather then directly access them like in this example.
See the [Template App] and [Dummy App] for further explanations regarding the code.



## Hide Objects
In the code snippet below you can see an easy way of hiding objects. <br>
Instead of a selection you can also use any other Bokeh models that can call a callback function.
Also every model that has the `visible` attribute can be hidden, this is not restricted to buttons.

```python
def change_display_mode(attr, old ,new):
    if new == "hide":
        hide_button.visible = False  # hides the button
    if new == "show":
        hide_button.visible = True   # shows the button

# object to hide
hide_button = Button(label="button", button_type="success", width=100)

# object that calls the callback which steers the visibility
hide_selection = Select(title="display mode:", value="show", options=["show", "hide"])
hide_selection.on_change('value', change_display_mode)
```

For more details visit the [Dummy App].

## Loading Sign
Define a loading symbol using CSS in the styles of the description file. <br>
When loading the html file in Div or LatexDiv, the class `lds-dual-ring` (or whatever name your loading symbol has in the styles) is available for further usage. <br>
You can change the visibility of the Div object or manipulate the layout by exchanging the objects as in `my_layout.children[0].children[1] = loading_sign`. 

```python
description_filename_loading = join(dirname(__file__), "description_loading.html")
description_loading = LatexDiv(text=open(description_filename_loading).read(), render_as_text=False, width=div_width)

loading_sign = Div(text="<div class=\"lds-dual-ring\"></div>", width=650, visible=False) 

my_layout = layout([column(description, fig, button)])
``` 

See the [Dummy App] and/or [Wavelet App](https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/WaveletApp) for more insights.


## Multiple Language Support
On can switch languages by providing a `.json` file and loading it into the python code. <br>
See the [Seesaw App](https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Seesaw) for more information. <br>



## Known Bugs

### Arrows do not update in figures

Problem: Despite of updating the data for arrows correctly, the plot does not change.
Solution: Instead of direct data assignment, use the stream method of ColumnDataSources and rollover of the length of the columns.
Extra tip: If you need to clear the data but want to keep the columns, use a negative rollover. 

buggy version
```python
cds_arrow.data = dict(xS=[1], xE=[2], yS=[1], yE=[1])
cds_arrow.data = dict(xS=[], xE=[], yS=[], yE=[])
```

workaround
```python
cds_arrow.stream(dict(xS=[1], xE=[2], yS=[1], yE=[1]), rollover=1) # rollover = size of columns, here 1
cds_arrow.stream(dict(xS=[], xE=[], yS=[], yE=[]), rollover=-1) # note the negative rollover
```

See [issue #9436](https://github.com/bokeh/bokeh/issues/9436) on Bokeh's Github.


### Arrow lines disappear in some parts of the plot
Problem: The arrow lines disappear at some point but arrow heads stay.
Solution: Position the figures on the first place of a column when defining the layout.

```python
#curdoc().add_root(column(Spacer(height=50),f,s_arrows))  # bug
curdoc().add_root(column(Spacer(height=50), column(f,s_arrows) )) # extra column with figure being at the first position
```

See [issue #9522](https://github.com/bokeh/bokeh/issues/9436) on Bokeh's Github.

### Chrome renders differently than Firefox

For
```python
p2.add_glyph(support_src,ImageURL(url="sp3", x=-0.0105, y=0.0, w=0.025, h=2, anchor="center"))
```
Firefox renders the picture with respect to w OR h, while Chrome renders the picture with respect to w AND h. The values of x and y might also affect the rendering. -> You should check if the output looks as desired in both Browsers.