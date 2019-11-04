Please conform to the following coding style. This way, everyone can understand, fix and update code of different apps quickly. <br>



## directory names
use underscores `_` for blank spaces, e.g. Shock_Response_Spectra [[/images/tick.svg|height=150px|tick]] <br>
do not use `-` or CamelCase style, e.g. Shock-Response-Spectra or ShockResponseSpectra [[/images/wrong.svg|height=15px|wrong]]

---

## main file structure
- short app description
- import structure
  - general imports (e.g. numpy)
  - bokeh imports
  - internal imports
  - code
  - curdoc().title ...

provide a template for this
maybe even a template folder including static/images, etc.

include picture similar to [here](https://github.com/nasa/trick/wiki/ATutArchitecture)

See dummy app for an example.

---

## import style
Do not use start imports, i.e. `from ... import *`! It is hard to understand the origin of a function or variable if it is not imported explicitly. Better use `from ... import foo, bar`.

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
from bokeh.plotting import figure
from bokeh.layouts import column, row
from bokeh.models import ColumnDataSource, Slider

# internal imports

# latex integration

```

---

## global variables
Try to avoid global variables! Otherwise the app might behave strangely. <br>
Usually you do not need the `global` keyword at all. Rather rely on the standard (file global) scope of Pythons list and dictionary. 
You can find examples (here) if you are not yet familiar with this concept. <br>
If you need the data to be displayed in plots, use Bokehs `ColumnDataSource` object instead of lists or dictionaries.

[add short example]

In case there is really no way to avoid variables marked with the global keyword (if you think there isn't, please contanct (...) before finalizing the app), 
use the following naming convention: `gl[APPNAME][VARNAME]` <br>
So to define the velocity in the Collision app for example, use `glCollisionVelocity`. 


---

<a name="namingconvenctions"></a>

## naming conventions
Some file or class names will repeat over several apps. To minimize the possibility of name conflicts when different apps run on the same server,
it is advisable to put app related additions in front of the actual name.

Name classes and corresponding files by the app name. For example in Mechanic_Apps/SDOF use the name `SDOF_Spring` for the spring class to avoid strange behaviour by unwanted imports. <br>
For larger app names, you can also choose abbreviations. Like `S3S_...` for names in the  App "Seismic threeDof structure". 


---


## general remarks
- Try to avoid very long and complex functions. It might be helpful to subdivide a function into several functions that partially solve a certain task.
- Try to avoid very long scripts. It is usually not a good idea to have more than **500 lines** of code in one script, no one can understand this.