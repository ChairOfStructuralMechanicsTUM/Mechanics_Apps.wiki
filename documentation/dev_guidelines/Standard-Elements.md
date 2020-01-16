Here we present a list of elements used in most of the apps. <br>
We distinguish between mechanical elements that appear quite often and bokeh elements which are essential to build a decent app.

[Template App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Template_App
[Dummy App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Dummy

- [Mechanical elements](#Mechanical-elements)
    - [SDOF](#SDOF-structure)
        - [2D coords](#2D-coordinates)
        - [mass](#Mass)
        - [spring](#Spring)
        - [dashpot](#Dashpot)
    - [Supports](#Supports)
    - [Vectors](#Vectors)
- [Bokeh elements](#Bokeh-elements)
    - [slider](#slider)
    - [buttons](#buttons)
    - [play/pause buttons](#playpause)
    - [figure](#figures)
        - [pan](#pan)
        - [reset](#reset)
        - [hover](#hover)
        - [wheelzoom](#wheelzoom)
        - [yzoom_in / yzoom_out](#yzoom)
        - [svg save](#svg-save)

# Mechanical elements

## SDOF structure

A complete SDOF structure consisting of a mass, spring and dashpot can be found in the [Template App]. <br>
Its single elements can also be used separately.

In the following, a short description of the classes used is given. <br>
`AN_...` stands for `App Name`, see [naming conventions](Coding-Style#namingconvenctions).

### 2D coordinates
This class `AN_Coord` handles 2D coordinates. <br>
By using the custom operations one saves duplicated code, and scaling or translating 2D objects becomes easier.

As an example you can see the code for multiplying (i.e. scaling) coordinates:
```python
    # define AN_Coord*num
    def __mul__(self,a):
        return AN_Coord(self.x*a,self.y*a)
```

This class could also be extended to 3D if necessary.


### Mass
For the mass an abstract class `AN_DiscreteMass` is used. This class is not meant to be added directly into the apps but the classes
`AN_RectangularMass` and `AN_CircularMass` are derived from it. Most likely you will use the circular mass.

The following methods are available:
- `changeMass(x)` changes the mass to value x
- `getMass()` returns the value of the current mass
- `moveTo(point)` moves the mass to a specific point in the coordinate system using the `AN_Coord` class.
- `plot(fig, color, width)` plots the mass into the figure named `fig`, `color` changes the color and `width` defines the line width <br> It is enough to call `plot(fig)` for the default settings (recommended).

Initialize the mass with `mass_obj = AN_CircularMass(mass, x, y, w, h)`, where `mass` sets the initial mass value, `x` and `y` define the position of the mass (center) and `w` and `h` set the width and height of the mass object. Since the aspect ratio might not fit in some plots, sometimes width and height have to be slightly different to visually plot a circular mass.


### Spring
The spring class `AN_Spring` provides an easy way to print springs.

The following methods are available:
- `changeSpringConst(new_constant)` changes the spring constant to `new_constant`
- `getSpringConstant()` returns the value of the current spring constant
- `plot(fig, color, width)` plots the spring into the figure named `fig`, `color` changes the color and `width` defines the line width <br> It is enough to call `plot(fig)` for the default settings (recommended). This method should only be called once for each object, update the plot using the `draw` method.
- `draw(start, end)` used to update the plot where `start` and `end` are 2D coordinates of `AN_Coord` defining the start and end position of the spring


Initialize the spring with `spring_obj = AN_Spring(start, end, x0, w, spring_constant, spacing)`, where `start` and `end` define the start and end position of the spring like in the draw method, `x0` defines the rest length of the spring, `w` is used to scale the width, the `spring_constant` sets the initial spring constant and `spacing` is used to steer the number of coils. The default value for the latter is 1. Smaller values mean more coils.

### Dashpot
A similar structure is used for the dashpot class `AN_Dashpot`, which builds a damper.

The following methods are available:
- `changeDamperCoeff(new_constant)` changes the damping coefficient to `new_constant`
- `getDampingCoefficient()` returns the value of the current damping coefficient
- `plot(fig, color, width)` plots the damper into the figure named `fig`, `color` changes the color and `width` defines the line width <br> It is enough to call `plot(fig)` for the default settings (recommended).  This method should only be called once for each object, update the plot using the `draw` method.
- `draw(start, end)` used to update the plot where `start` and `end` are 2D coordinates of `AN_Coord` defining the start and end position of the dashpot

Initialize the dashpot with `damper_obj = AN_Dashpot(start, end, w, damping_coeff)`, where `start` and `end` define the start and end position of the dashpot like in the draw method, `w` is used to scale the width, and the `damping_coeff` sets the initial damping coefficient.


## Supports
We use svg images to plot standardized supports.

[[/images/slide_support.svg]]  &nbsp; &nbsp;
[[/images/fixed_support.svg]]

All standard images can be found in the [Template App].


## Vectors

For vectors make use of the `Arrow` models from Bokeh. <br>
It is suggested to use the following settings:
- color: official TUM orange (see [TUM colors](Coding-Style#colors) and its definitions in the [Template App])
- shape: either use `OpenHead` or `Normalhead` for the arrow head
The length, thickness, etc. of course depends on your application.

```python
cds_arrow = ColumnDataSource(data=dict(xS=[1], xE=[3], yS=[1], yE=[1]))
# use either Normalheads or Openheads and orange color by default
#arrow_glyph = Arrow(end=NormalHead(line_color=c_orange, fill_color=c_orange), x_start='xS', y_start='yS', x_end='xE', y_end='yE', line_color=c_orange, source=cds_arrow)
arrow_glyph = Arrow(end=OpenHead(line_color=c_orange), x_start='xS', y_start='yS', x_end='xE', y_end='yE', line_color=c_orange, source=cds_arrow)
figure_name.add_layout(arrow_glyph)
```

<!-- e.g. from seesaw app?

```python
# data ({start, end, label} position)
F1_source = ColumnDataSource(dict(xS=[0], xE=[0], yS=[F_total/2], yE=[0], xL=[1], yL=[5], name=["F_1"]))

# color, shape
F1_arrow_glyph = Arrow(end=OpenHead(line_color="#E37222", line_width=4, size=10),
    x_start='xS', y_start='yS', x_end='xE', y_end='yE', line_width=4, source=F1_source,line_color="#E37222")

# label
F1_label_glyph=LatexLabelSet(x='xL', y='yL', text='name', text_font_size="15pt", level='glyph', source=F1_source)

# send to plot
plot.add_layout(F1_arrow_glyph)
plot.add_layout(F1_label_glyph)
``` -->


# Bokeh elements

## slider
Sliders are very useful when it comes to user input for continuous changes like altering the length of some arrow.

```python
def slider_cb_fun(attr, old, new):
    # define functionality
    pass

example_slider = Slider(title="example", value=0.0, start=0.0, end=10.0, step=0.5, width=400)
example_slider_latex = LatexSlider(title="\\text{example}", value=0.0, start=0.0, end=10.0, step=0.5, width=400)
example_slider.on_change('value',slider_cb_fun) # callback function
```

## buttons
Buttons should be used for rare changes or starting and ending callbacks for animations. <br>
Radio buttons are mostly used to change single parameters of a system or switching between different models. <br>
Set the width explicitly to avoid weird stretching behaviors. <br>
For the radio buttons the parameter `new` in the callback functions holds the position of the button which was pressed, counting from 0.

```python
def button_cb_fun():
    # define functionality
    pass

example_button = Button(label="button", button_type="success", width=100)
example_button.on_click(button_cb_fun)


def radio_cb_fun(attr, old, new):
    # define functionality
    pass

radio_button_group = RadioButtonGroup(labels=["setting 1", "setting 2", "setting 3"], active=0, width=300)
radio_button_group.on_change('active', radio_cb_fun)
```

<a name="playpause"></a>

## play/pause buttons
Since they are not to hard to code and appear in many apps, one can fuse a start/stop or play/pause button into only a single button widget. <br>
This is useful for starting and pausing animations.


```python
def pp_button_cb_fun():
    # define functionality
    pass

def play_pause():
    if play_pause_button.label == "Play":
        global_vars["callback_id"] = curdoc().add_periodic_callback(pp_button_cb_fun,100)
        play_pause_button.label = "Pause"
        bokeh_object.disabled = True # optional
    elif play_pause_button.label == "Pause":
        curdoc().remove_periodic_callback(global_vars["callback_id"])
        play_pause_button.label = "Play"
        bokeh_object.disabled = False # optional


play_pause_button = Button(label="Play", button_type="success", width=100)
play_pause_button.on_click(play_pause) 
```
If play is pressed, a periodic callback which calls `pp_button_cb_fun()` every 100 ms is created and the button label switches to pause. Disable bokeh objects like sliders or other buttons that should not be used while the simulation runs. <br>
If pause is pressed, the callback is removed and the button label switches back to play. The disabled bokeh objects can be enabled again.

A more detailed code with explanation can be found in the [Dummy App].

## figures
Basically no app without figures. These are the key elements for visualizations.

Explicitly define height and width of a plot aswell as its ranges. Provide tools if necessary (see below). <br>
It is possible to change the ranges in callback functions but usually the automatic scaling works well enough.
However it is advised to choose the initial ranges in such a way that no adjustments have to be done during simulations.

```python
figure_name = figure(title="Example Figure", x_range=(-1,5), y_range=(-0.5,2.5), height=300, width=400, tools="")
```


### important tools
Basic tools that appear in most of the apps are listed here. <br>
One can include these tools in different coding styles.
The most common use here is 
```python
from bokeh.plotting import figure
fig = figure(title="test figure", tools="pan, reset", toolbar_location="right")
```
As an alternative you can also import the tools separately if you need to change the default settings of that tool.
```python
from bokeh.plotting import figure
from bokeh.models.tools import ResetTool
fig = figure(title="test figure")
fig.add_tools(ResetTool())
fig.toolbar_location = "right"
```

In this snippet we list all tools described below. If you need other tools, see [further tools](#further-tools).

```python
# tools attribute in figure object
tools="pan, reset, hover, ywheel_zoom, yzoom_in, yzoom_out, save"
output_backend="svg"  # set this attribute for svg save (default is png)

# alternative using imports
from bokeh.models.tools import PanTool, ResetTool, HoverTool, WheelZoomTool, ZoomInTool, ZoomOutTool, SaveTool
```


#### [[/images/tool_icon_pan.png|height=20px]] pan
Click on the image and move it around while holding the mouse button.


By adding a dimensions tag, you can also set the pan tool to only pan in x- or y-direction.
```python
fig.add_tools(PanTool(dimensions="width"))  # x-direction
fig.add_tools(PanTool(dimensions="height")) # y-direction
```

[[/images/tool_default.png|width=300px]] [[/images/tool_howto_pan.png|width=300px]]


#### [[/images/tool_icon_reset.png|height=20px]] reset
Click on this symbol to reset the plot to its original position.

[[/images/tool_howto_pan.png|width=300px]] [[/images/tool_default.png|width=300px]]

#### [[/images/tool_icon_hover.png|height=20px]] hover
When active, you can hover over graphs and investigate the coordinates or other information of the point of interest.

The position of the tooltip which opens when hovering over a data point can be adjusted:
```python
fig.add_tools(HoverTool(attachment="right")) # always display right to the point
```
By default it is placed automatically such that it fits into the plot.

[[/images/tool_default.png|width=300px]] [[/images/tool_howto_hover.png|width=300px]]

#### [[/images/tool_icon_wheelzoom.png|height=20px]] wheelzoom
With this tool being active, you can zoom in and out using the mouse wheel. Place the curser over the area you want to zoom. <br>
This can be fixed for only y- or x-dimension, like in [pan](#pan). <br>

Additionally, the speed can be set here. Values should be between 0.001 and 0.09. <br>
Usually the default setting is good enough though.
```python
fig.add_tools(WheelZoomTool(speed=0.005))
```

[[/images/tool_default.png|width=300px]] [[/images/tool_howto_wheelzoom.png|width=300px]]

<a name="yzoom"></a>

#### [[/images/tool_icon_yzoomin.png|height=20px]] [[/images/tool_icon_yzoomout.png|height=20px]] yzoom_in / yzoom_out
With this tool being active, you can zoom in and out the y-plane by clicking on the symbol. The x-range of the plot will still be fixed, only the y-range changes. <br>
The same tool also exists for the x-plane.

[[/images/tool_default.png|width=300px]] [[/images/tool_howto_yzoomin.png|width=300px]]

[[/images/tool_default.png|width=300px]] [[/images/tool_howto_yzoomout.png|width=300px]]


#### [[/images/tool_icon_save.png|height=20px]] svg save
Clicking on this tool opens a download dialog. Figures with this tool provided will be saved as an image in svg format.

```python
fig = figure(title="test figure", tools="save", output_backend="svg")

# or
fig = figure(title="test figure", tools="")
fig.add_tools(SaveTool())
fig.output_backend = "svg"
```

**WARNING**: This currently does not work if the figure contains [Arrow](https://docs.bokeh.org/en/latest/docs/reference/models/annotations.html?#bokeh.models.annotations.Arrow) glyphs! In this case use the default canvas output, which provides images in png format.

[[/images/tool_default.png|width=300px]] [[/images/tool_howto_save_en.png|width=300px]]


#### further tools
Bokeh offers a lot more tools which can be found in their [documentation](http://docs.bokeh.org/en/latest/docs/reference/models/tools.html). <br>
Even custom tools can be coded in JavaScript.




<br><br><br>

[Next page (LaTeX Support)](LaTeX-Support)