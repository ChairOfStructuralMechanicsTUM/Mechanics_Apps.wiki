Please conform to the following coding style. This way, everyone can understand, fix and update code of different apps quickly. <br>

## Overview
- [naming conventions](#namingconvenctions)
- [main file structure](#main-file-structure)
- [import style](#import-style)
- [global variables](#global-variables)
- [plots](#plots)
- [colors](#colors)
- [general remarks](#generalremarks)

---

<a name="namingconvenctions"></a>

## directory names
[[/images/tick.svg|height=15px|tick]] use underscores `_` for blank spaces, e.g. Shock_Response_Spectra <br>
[[/images/wrong.svg|height=15px|wrong]] do not use `-` or CamelCase style, e.g. Shock-Response-Spectra or ShockResponseSpectra

## branch names
When creating a new branch, name it after the app you are working on and your initials: `Appname_Initials`. So for example if you update the app `Collision` and your name is `Tony Stark`, name your branch `Collision_TS`. <br>
Sometimes you might have to change several apps. Then instead of the app name use another meaningful and short (!) description of your task.

## class names
Some file or class names will repeat over several apps. To minimize the possibility of name conflicts when different apps run on the same server,
it is advisable to put app related additions in front of the actual name.

Name classes and corresponding files by the app name. For example in Mechanic_Apps/SDOF use the name `SDOF_Spring` for the spring class to avoid strange behaviour by unwanted imports. <br>
For larger app names, you can also choose abbreviations, like `S3S_...` for names in the  App "Seismic threeDof structure". 

For instance note that in the [later example](#mainfilestructure) file for the main file structure we abbreviate `App Name` with `AN_` in the internal imports. 

## slider titles
For sliders use either the convention `name [unit]: value` or `symbol = value unit`, depending on whether symbols were defined in the description text before or not. <br>
You can see examples [here](LaTeX-Support#latexslider).

---

<a name="mainfilestructure"></a>

## main file structure
- short app description
- import structure
  - general imports (e.g. numpy)
  - bokeh imports
  - internal imports
- code
- curdoc().add_root and curdoc().title ...


```python

"""
App Name - does this and that

"""
# general imports
import numpy as np

# bokeh imports
from bokeh.io import curdoc

# internal imports
from AN_helper import AN_mass

# latex integration
[...]
from latex_support import LatexDiv

#---------------------------------------------------------------------#

### your awesome code with detailed comments ###

#---------------------------------------------------------------------#

# add app description text
description_filename = join(dirname(__file__), "description.html")
description = LatexDiv(text=open(description_filename).read(), render_as_text=False, width=1200)

# send to window
curdoc().add_root(column(description))
curdoc().title = split(dirname(__file__))[-1].replace('_',' ').replace('-',' ')  # get path of parent directory and only use the name of the Parent Directory for the tab name. Replace underscores '_' and minuses '-' with blanks ' '
```

This code snippet shows the basic structure of every `main.py`. <br>
For a more detailed suggestion of how to structure your code, please have a look at the [Template App](Creating-Apps).

---

## import style
Do not use star imports, i.e. `from ... import *`! It is hard to understand the origin of a function or variable if it is not imported explicitly. Better use `from ... import foo, bar`.

Please use the following structure when importing files:

```python
# general imports
import numpy as np
from math import sin, cos, pi, radians

# bokeh imports
from bokeh.io import curdoc
from bokeh.plotting import figure
from bokeh.layouts import column, row, Spacer
from bokeh.models import ColumnDataSource, Slider, Button, Select, CustomJS

# internal imports
from DY_ball import DY_ball

# latex integration
from os.path import dirname, join, split, abspath
import sys, inspect
currentdir = dirname(abspath(inspect.getfile(inspect.currentframe())))
parentdir = join(dirname(currentdir), "shared/")
sys.path.insert(0,parentdir) 
from latex_support import LatexDiv, LatexSlider
```

If you don't need imports from a specific categroy, leave the headline and an empty line:

```python
# general imports
import numpy as np

# bokeh imports
from bokeh.io import curdoc
from bokeh.layouts import column, row

# internal imports

# latex integration

```

In case of many imports from another file, it is a good advice to use parentheses and sort the imports over mutliple lines based on their use:

```python
from AN_helper import (
        figure_list, fig_values,
        XLines, YLines,
        alpha, alpha_max,
        maxD, maxR,
        TX0, TY0
        )
```

Also make sure to delete imports that are not needed in the final code version to avoid confusion.

---

## global variables
Try to **avoid global variables**! Otherwise the app might behave strangely. <br>
Usually you do not need the `global` keyword at all. Rather rely on the standard (file global) scope of Pythons list and dictionary (so called `mutable` objects).

```python
# there are mutable objects
test_list = [7,3,5,2]

# and immutable objects
test_string = "hello"

test_list.sort() # sort list
test_string.upper() # change letters to upper case

print(test_list) # list is sorted  # ouput: [2, 3, 5, 7]
print(test_string) # string has not changed # output: hello

test_string_upper = test_string.upper()

print(test_string_upper) # the new string is upper case # output: HELLO
```

If one needs to change immutable objects (like int, float, string, ...), you actually have to create new objects, like in the example above using the new variable `test_string_upper`. <br>
However, to make immutable objects accessible on global scope, you can put them into mutable objects like lists or dictionaries. See the example below:

```python
test_int = 42
glob_var_list = [test_int]
glob_var_dict = dict(x=test_int)

def foo1():
    test_int += 2 

def foo2():
    global test_int
    test_int += 2

def foo3():
    glob_var_list[0] += 2
    glob_var_dict['x'] += 2

#foo1() # does not work, test_int not referenced
#foo2() # works, but uses global keyword - we don't want this here
foo3()

print(test_int)
print(glob_var_list)
print(glob_var_dict)
```
In `foo1` the variable `test_int` is not declared. It only has local scope inside the function, since it is immutable. <br>
In `foo2` one can extend the local to global scope, **BUT**:  we want to avoid the global keyword! <br>
__**Solution:**__ Put `test_int` into a list or dictionary, and keep altering the content of this list/dict. <br>
This also works with `ColumnDataSource` ojects from bokeh, since the data lies inside a dictionary: 
```python
cds = ColumnDataSource(data = dict(x=[test_int], y=[test_int])
```
However, such a `ColumnDataSource` is like an overkill for this. Only use it, if you need the data as source for plots:
```python
plot.circle(x='x', y='y', source=cds)
```


You can find more examples [here](http://christophe.vandeplas.com/2011/06/python-global-variables.html) and [here](https://stackoverflow.com/questions/8056130/immutable-vs-mutable-types) if you are not yet familiar with this concept. Also please try to understand the examples above and code own examples to get a better understanding. For links to further information about Python have a look at [this page](Further-Information). <br>


<!-- <sub>
In case there is really no way to avoid variables marked with the global keyword (if you think there isn't, please contanct your supervisor before finalizing the app), 
use the following naming convention: `gl[APPNAME][VARNAME]` <br>
So to define the velocity in the Collision app for example, use `glCollisionVelocity`.
</sub> -->

As a suggested naming convention use `glob_var(s)` or `global_var(s)`.
The point is, that it should be clear which variables are used and altered globally. <br>
In principle it would be enough to just use one dictionary and name the keys like the variables you would have defined, but for the sake of clarity in some cases more dicts or lists make sense.


```python
# definition example
global_vars = dict(callback_id=callback_id,
                   current_x = 0.0,
                   current_v = 0.0)...
glob_fun_list = [foo1, foo2, foo3]

# call example
global_vars["callback_id"]
glob_fun_list[0]
```

---

## plots
For all plots/figures it holds that you should use as few tools as possible. Only provide tools that are really beneficial when it comes to analyze the output.

Every plot (to be clarified) should have the svg-tool in order to download the figure in svg format (__Remark__: does not work if Arrow glyph is involved). Also we conventionally do not show the Bokeh logo above the toolbar. This is achieved by `fig.toolbar.logo = None`, where `fig` is the figure object. Alternatively, if you don't need any tools at all, one can also hide the logo directly when building the figure as in `fig = figure(title="my figure", toolbar_location=None)`.

A list of important tools can be found in [Standard Elements](Standard-Elements).

---

## colors
Use the [official TUM colors](https://portal.mytum.de/corporatedesign/index_html/stylesweb/index_farben)! <br>

Blue and black for basic plots/lines. <br>
Green and orange if more objects/lines are visible in the plot. <br>
Force arrows should be colored in orange, except if they could overlap and need to be distinguished (like in the Maxwell Reciprocity app).  <br>

Do not just use the color names, i.e. `color="blue"`, but the explicitly defined hex-codes `color="#3070b3"` which can be found on the linked page or the [Template App](Creating-Apps). You have to login with your TUM mail and password to gain access. <br>

__Remark__: We use official TUM colors since these apps are also sometimes presented at conferences. <br>
If your app follows other purposes or you are not a TUM member but like the idea, you can of course use different colors of your preference.

---

<a name="generalremarks"></a>

## general remarks
- Try to **avoid very long and complex functions**. It might be helpful to subdivide a function into several functions that partially solve a certain task.
- Try to avoid very long scripts. It is usually not a good idea to have more than **500 lines** of code in one script, no one can understand this.
- It is advisable to **define constants in an extra file** and explicitly import the specific constant variables where needed. Using this structure one can easily change their values without having to look through the whole code whether somewhere hardcoded constant values appear. If only a little amount of constants is used one can of course just place them on top of the main file, right after the imports. An example for a good use of constants would be initial slider values or external pictures loaded from `/static/images`.
- **Align** the text, figures and widgets in a pleasant way. Single parts should not stick out but follow mostly flush left and right format. If it is not possible to strictly align everything both left and right, aim at prominent marks like the start of plots, buttons, etc.


<br><br><br>

[Next page (Standard Elements)](Standard-Elements)