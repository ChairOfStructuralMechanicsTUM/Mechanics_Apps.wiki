List of standard elements used in the Bokeh Apps
link to code
-> maybe put them in new folder


- Mechanical elements
    - SDOF
        - 2D coords
        - mass
        - spring
        - dashpot
    - Supports
    - Vectors
- Bokeh elements
    - slider
    - buttons
        - normal buttons
        - play/pause buttons
        - radio buttons
    - [figure](#figures)
        - [pan](#pan)
        - [reset](#reset)
        - [hover](#hover)
        - [wheelzoom](#wheelzoom)
        - [yzoom_in / yzoom_out](#yzoom)
        - [svg save](#svg-save)

# SDOF structure

its single elements can also be used seperately

can be found in the template app

## 2D coordinates
could also be extended to 3D if necessary


## Mass
size, color, ...



## Spring


## Dashpot



# Vectors

- thickness
- length
- shape (e.g. type of head)
- color
- label 

e.g. from seesaw app?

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
```

## Force Vector
with label / without label


# Supports
svg picture like in bending beam

[[/images/auflager01.svg]]

[[/images/auflager02.svg]]



# Bokeh elements

## slider

```python
def slider_cb_fun(attr,old,new):
    # define functionality
    pass

example_slider = Slider(title="example", value=0.0, start=0.0, end=10.0, step=0.5, width=400)
example_slider_latex = LatexSlider(title="\\text{example}", value=0.0, start=0.0, end=10.0, step=0.5, width=400)
example_slider.on_change('value',slider_cb_fun) # callback function
```

## buttons

```python
def button_cb_fun():
    # define functionality
    pass

example_button = Button(label="button", button_type="success", width=100)
example_button.on_click(button_cb_fun)
```


## play/pause buttons
useful for starting and pausing animations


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
If play is pressed, a periodic callback which calls pp_button_cb_fun() every 100 ms is created and the button label switches to pause. Disable bokeh objects like sliders or other buttons that should not be used while the simulation runs. <br>
If pause is pressed, the callback is removed and the button label swtiches back to play. The disabled bokeh objects can be enabled again.

more detailed explanation can be found in the Dummy App

## figures

```python
figure_name = figure(title="Example Figure", x_range=(-1,5), y_range=(-0.5,2.5), height=300, width=400, tools="")
```

define standard range, size, tools?


### important tools
Basic tools that appear in most of the apps are listed here. <br>
One can include these tools in differnt coding styles.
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
(image)  Click on the image and move it around while holding the mouse button.


By adding a dimensions tag, you can also set the pan tool to only pan in x- or y-direction.
```python
fig.add_tools(PanTool(dimensions="width"))  # x-direction
fig.add_tools(PanTool(dimensions="height")) # y-direction
```

[[/images/tool_default.png|width=200px]] [[/images/tool_howto_pan.png|width=200px]]

two example images - different view

#### [[/images/tool_icon_reset.png|height=20px]] reset
Click on this symbol to reset the plot to its original position.

[[/images/tool_howto_pan.png|width=250px]] [[/images/tool_default.png|width=250px]]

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

[[/images/tool_default.png]] [[/images/tool_howto_wheelzoom.png]]

<a name="yzoom"></a>

#### [[/images/tool_icon_yzoomin.png|height=20px]] [[/images/tool_icon_yzoomout.png|height=20px]] yzoom_in / yzoom_out
(image) With this tool being active, you can zoom in and out the y-plane by clicking on the symbol. The x-range of the plot will still be fixed, only the y-range changes. <br>
The same tool also exists for the x-plane.

[[/images/tool_default.png]] [[/images/tool_howto_yzoomin.png]]
                             [[/images/tool_howto_yzoomout.png]]
<!-- [[/images/tool_default]] [[/images/tool_howto_yzooxmout]] -->


#### [[/images/tool_icon_save.png]] svg save
(image) Clicking on this tool opens a download dialog. Figures with this tool provided will be saved as an image in svg format.

```python
fig = figure(title="test figure", tools="save", output_backend="svg")

# or
fig = figure(title="test figure", tools="")
fig.add_tools(SaveTool())
fig.output_backend = "svg"
```

**WARNING**: This currently does not work if the figure contains [Arrow](https://docs.bokeh.org/en/latest/docs/reference/models/annotations.html?#bokeh.models.annotations.Arrow) glyphs! In this case use the default canvas output, which provides images in png format.

[[/images/tool_default.png]] [[/images/tool_howto_save.png]]


#### further tools
Bokeh offers a lot more tools which can be found in their [documentation](http://docs.bokeh.org/en/latest/docs/reference/models/tools.html). <br>
Even custom tools can be coded in JavaScript.




<br><br><br>

[Next page (LaTeX Support)](LaTeX-Support)