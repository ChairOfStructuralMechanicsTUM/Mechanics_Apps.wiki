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

## 2D coordinates
could also be extended to 3D if necessary

```python
from math import sqrt

class Appname_Coord(object):
    # initialise class
    def __init__(self,x,y):
        self.x=x
        self.y=y
    
    # define Appname_Coord+Appname_Coord
    def __add__(self,A):
        return Appname_Coord(self.x+A.x,self.y+A.y)

    # define Appname_Coord+=Appname_Coord
    def __iadd__(self,A):
        self.x+=A.x
        self.y+=A.y
        return self
    
    # define Appname_Coord-Appname_Coord
    def __sub__(self,A):
        return Appname_Coord(self.x-A.x,self.y-A.y)
    
    # define Appname_Coord-=Appname_Coord
    def __isub__(self,A):
        self.x-=A.x
        self.y-=A.y
        return self
    
    # define Appname_Coord*num
    def __mul__(self,a):
        return Appname_Coord(self.x*a,self.y*a)
    
    # define num*Appname_Coord
    def __rmul__(self,a):
        return Appname_Coord(self.x*a,self.y*a)
    
    # define Appname_Coord*=num
    def __imul__(self,a):
        self.x*=a
        self.y*=a
        return self
    
    # define Appname_Coord/num
    def __div__(self,a):
        return Appname_Coord(self.x/a,self.y/a)
    
    # define Appname_Coord/=num
    def __idiv__(self,a):
        self.x/=a
        self.y/=a
        return self
    
    # define -Appname_Coord
    def __neg__(self):
        return Appname_Coord(-self.x,-self.y)
    
    # define Appname_Coord==Appname_Coord
    def __eq__ (self,A):
        # leave room for rounding errors
        return (abs(self.x-A.x)<1e-10 and abs(self.y-A.y)<1e-10)
    
    # define Appname_Coord!=Appname_Coord
    def __neq__(self,A):
        return (not (self==A))
    
    # define what is printed by print
    def __str__(self):
        return "("+str(self.x)+", "+str(self.y)+")"
    
    # function returning the norm
    def norm(self):
        return float(sqrt(self.x**2+self.y**2))
    
    # function returning the direction
    def direction(self):
        return Appname_Coord(self.x/self.norm(),self.y/self.norm())
    
    # function returning the perpendicular direction
    def perp(self):
        return Appname_Coord(self.y/self.norm(),-self.x/self.norm())
    
    def copy(self):
        return Appname_Coord(self.x,self.y)
    
    def prod_scal(self,A):
        return self.x*A.x+self.y*A.y

```

## Mass
size, color, ...


```python
from bokeh.models import ColumnDataSource
from Appname_Coord import Appname_Coord
from abc import ABCMeta, abstractmethod

class Appname_DiscreteMass(object):
    __metaclass__ = ABCMeta
    ## create mass
    @abstractmethod
    def __init__ (self, mass):
        # initialise value
        self.mass=mass
        # create vector of external forces (besides gravity) acting on the mass
        self.nextStepForces=[]
        self.nextStepObjForces=[]
        # initialise velocity
        self.v=Appname_Coord(0,0)
        #create the (empty) shape
        self.shape=ColumnDataSource
    
    def changeMass(self,mass):
        self.mass=mass

    @property
    def getMass(self):
        return self.mass

    @abstractmethod
    def plot(self,fig,colour,width):
        pass

    @abstractmethod
    def moveTo(self,x,y,w,h):
        pass

### Types of Masses

class Appname_RectangularMass(Appname_DiscreteMass):
    def __init__ (self, mass, x, y, w, h):
        Appname_DiscreteMass.__init__(self,mass)
        # create ColumnDataSource
        self.shape = ColumnDataSource(data=dict(x=[x,x,x+w,x+w],y=[y,y+h,y+h,y]))
    
    # add RectangularMass to figure
    def plot(self,fig,colour="#0065BD",width=1):
        fig.patch(x='x',y='y',color=colour,source=self.shape,line_width=width)
    
    # displace mass to position (used for reset)
    def moveTo(self,x,y,w,h):
        temp=dict(x=[x,x,x+w,x+w],y=[y,y+h,y+h,y])
        # update ColumnDataSource
        self.shape.data=temp

class Appname_CircularMass(Appname_DiscreteMass):
    def __init__ (self, mass, x=0, y=0, w=0, h=0):
        Appname_DiscreteMass.__init__(self,mass)
        # create ColumnDataSource
        self.shape = ColumnDataSource(data=dict(x=[x],y=[y],w=[w],h=[h]))
    
    # add CircularMass to figure
    def plot(self,fig,colour="#3070b3",width=1):
        fig.ellipse(x='x',y='y',width='w',height='h',color=colour,source=self.shape,line_width=width)
    
    # displace mass to position (used for reset)
    def moveTo(self,point):
        temp=dict(x=[point[0]], y=[point[1]], w=[self.shape.data['w'][0]], h=[self.shape.data['h'][0]])
        # update ColumnDataSource
        self.shape.data=temp
```




## Spring


```python
from bokeh.models import ColumnDataSource
from math import floor
from Appname_Coord import Appname_Coord

class Appname_Spring(object):
    ## create spring
    def __init__(self,start,end,x0,spring_constant=50.0,spacing = 1.0):
        start=Appname_Coord(start[0],start[1])
        end=Appname_Coord(end[0],end[1])
        # define spring constant
        self.spring_constant=spring_constant
        # define rest length
        self.length = x0
        # define the number of coils with respect to the relaxed position of the spring
        self.nCoils=int(floor(self.length/spacing))
        # Create ColumnDataSource
        self.Position = ColumnDataSource(data=dict(x=[],y=[]))
        # draw spring
        self.draw(start,end)
    
    ## define spring co-ordinates
    def draw(self,start,end):
        self.start=start.copy()
        self.end=end.copy()
        # find direction along which spring lies
        # (not normalised)
        direction = end-start
        # find normalising constant (=length)
        length = direction.norm()
        self.direction = Appname_Coord(direction.x/length,direction.y/length)
        # define (normalised) perpendicular vector for spike directions
        perpVect = Appname_Coord(direction.y/length,-direction.x/length)
        # create values to help with loop
        Pos=dict(x=[],y=[])
        Zero=Appname_Coord(0,0)
        wiggle=[Zero,perpVect,Zero,-perpVect]
        
        # add first points
        Pos['x'].append(start.x)
        Pos['y'].append(start.y)
        
        # loop over each coil
        for i in range(0,self.nCoils):
            # loop over the 4 points in the coil
            for j in range(0,4):
                # save points
                stepx = direction.x*0.05+direction.x*0.9*float(i+j/4.0)/self.nCoils+wiggle[j].x
                stepy = direction.y*0.05+direction.y*0.9*float(i+j/4.0)/self.nCoils+wiggle[j].y
                Pos['x'].append(start.x+stepx)
                Pos['y'].append(start.y+stepy)
        
        # add final points
        Pos['x'].append(end.x-0.05*direction.x)
        Pos['y'].append(end.y-0.05*direction.y)
        Pos['x'].append(end.x)
        Pos['y'].append(end.y)
        
        # add calculated points to figure
        self.Position.data=Pos
        # return current length
        return length
    
    ## draw spring on figure
    def plot(self,fig,colour="black",width=1):
        fig.line(x='x',y='y',color=colour,source=self.Position,line_width=width)
    
    def changeSpringConst(self,spring_constant):
        self.spring_constant=spring_constant

    @property
    def getSpringConstant(self):
        return self.spring_constant
```

## Dashpot

```python
from bokeh.models import ColumnDataSource
from Appname_Coord import Appname_Coord
from copy import deepcopy

class Appname_Dashpot(object):
    def __init__(self,start,end,damping_constant=1.0):
        start=Appname_Coord(start[0],start[1])
        end=Appname_Coord(end[0],end[1])
        # define dashpot constant
        self.damping_constant=damping_constant
        # save points
        self.start=start
        self.end=end
        self.origStart=start
        self.origEnd=end
        # find direction along which dashpot lies
        # (not normalised)
        self.direction = end-start
        # define (normalised) perpendicular vector for spike directions
        perpVect = self.direction.perp()
        self.CasingStart=dict(x=[end.x-self.direction.x/8.0+perpVect.x/2.0,
            start.x+self.direction.x/8.0+perpVect.x/2.0,start.x+self.direction.x/8.0-perpVect.x/2.0,
            end.x-self.direction.x/8.0-perpVect.x/2.0],y=[end.y-self.direction.y/8.0+perpVect.y/2.0,
            start.y+self.direction.y/8.0+perpVect.y/2.0,start.y+self.direction.y/8.0-perpVect.y/2.0,
            end.y-self.direction.y/8.0-perpVect.y/2.0])
        self.Line1Start=dict(x=[start.x,
            start.x+self.direction.x/8.0],y=[start.y,start.y+self.direction.y/8.0])
        self.PistonStart=dict(x=[end.x-self.direction.x/2.0+perpVect.x/2.0,
            end.x-self.direction.x/2.0-perpVect.x/2.0], y=[end.y-self.direction.y/2.0+perpVect.y/2.0,
            end.y-self.direction.y/2.0-perpVect.y/2.0])
        self.Line2Start=dict(x=[end.x,
            end.x-self.direction.x/2.0],y=[end.y,end.y-self.direction.y/2.0])
        # Create ColumnDataSources with initial positions
        self.Casing = ColumnDataSource(data=self.CasingStart)
        self.Line1 = ColumnDataSource(data=self.Line1Start)
        self.Piston = ColumnDataSource(data=self.PistonStart)
        self.Line2 = ColumnDataSource(data=self.Line2Start)
        self.direction=self.direction.direction()
    
    ## define dashpot co-ordinates
    def draw(self,start,end):
        # can't be based on previous as bokeh too slow
        casing=deepcopy(self.CasingStart)
        line1=deepcopy(self.Line1Start)
        displacement=start-self.origStart
        for i in range(0,4):
            casing['x'][i]+=displacement.x
            casing['y'][i]+=displacement.y
        for i in range(0,2):
            line1['x'][i]+=displacement.x
            line1['y'][i]+=displacement.y
        
        piston=deepcopy(self.PistonStart)
        line2=deepcopy(self.Line2Start)
        displacement=end-self.origEnd
        for i in range(0,2):
            piston['x'][i]+=displacement.x
            piston['y'][i]+=displacement.y
            line2['x'][i]+=displacement.x
            line2['y'][i]+=displacement.y
        
        # add calculated points to figure
        self.Casing.data=casing
        self.Line1.data=line1
        self.Piston.data=piston
        self.Line2.data=line2
        
        displacement = end-self.end+start-self.start
        
        self.start=start.copy()
        self.end=end.copy()
        
        # return total displacement
        return displacement.prod_scal(self.direction)
    
    ## draw dashpot on figure
    def plot(self,fig,colour="black",width=1):
        fig.line(x='x',y='y',color=colour,source=self.Casing,line_width=width)
        fig.line(x='x',y='y',color=colour,source=self.Piston,line_width=width)
        fig.line(x='x',y='y',color=colour,source=self.Line1,line_width=width)
        fig.line(x='x',y='y',color=colour,source=self.Line2,line_width=width)
    
    def changeDamperCoeff(self,damping_constant):
        self.damping_constant=damping_constant

    @property
    def getDampingCoefficient(self):
        return self.damping_constant

```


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


#### pan
(image)  Click on the image and move it around while holding the mouse button.


By adding a dimensions tag, you can also set the pan tool to only pan in x- or y-direction.
```python
fig.add_tools(PanTool(dimensions="width"))  # x-direction
fig.add_tools(PanTool(dimensions="height")) # y-direction
```

two example images - different view

#### reset
[[/images/icon_reset.png|height=15px]] Click on this symbol to reset the plot to its original position.

#### hover
[[/images/icon_reset.png]] When active, you can hover over graphs and investigate the coordinates of the point of interest.

The position of the tooltip which opens when hovering over a data point can be adjusted:
```python
fig.add_tools(HoverTool(attachment="right")) # always display right to the point
```
By default it is placed automatically such that it fits into the plot.

#### wheelzoom [[/images/icon_reset.png]] 
With this tool being active, you can zoom in and out using the mouse wheel. Place the curser over the area you want to zoom. <br>
This can be fixed for only y- or x-dimension, like in [pan](#pan). <br>

Additionally, the speed can be set here. Values should be between 0.001 and 0.09. <br>
Usually the default setting is good enough though.
```python
fig.add_tools(WheelZoomTool(speed=0.005))
```

<a name="yzoom"></a>

#### [[/images/icon_reset.png]] yzoom_in / yzoom_out
(image) With this tool being active, you can zoom in and out the y-plane by clicking on the symbol. The x-range of the plot will still be fixed, only the y-range changes. <br>
The same tool also exists for the x-plane.



#### svg save
(image) Clicking on this tool opens a download dialog. Figures with this tool provided will be saved as an image in svg format.

```python
fig = figure(title="test figure", tools="save", output_backend="svg")

# or
fig = figure(title="test figure", tools="")
fig.add_tools(SaveTool())
fig.output_backend = "svg"
```

**WARNING**: This currently does not work if the figure contains [Arrow](https://docs.bokeh.org/en/latest/docs/reference/models/annotations.html?#bokeh.models.annotations.Arrow) glyphs! In this case use the default canvas output, which provides images in png format.


#### further tools
Bokeh offers a lot more tools which can be found in their [documentation](http://docs.bokeh.org/en/latest/docs/reference/models/tools.html). <br>
Even custom tools can be coded in JavaScript.




<br><br><br>

[Next page (LaTeX Support)](LaTeX-Support)