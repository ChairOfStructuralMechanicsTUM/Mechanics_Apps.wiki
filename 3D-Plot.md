[Template App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Template_App
In the following, we will present how to create 3D plots using Bokeh.

## Overwiew
- [AN_surface3d.py](#AN_surface3d.py)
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

Since Bokeh does not fully support 3D plots, it is necessary to extend Bokeh by creating custom user extensions. In order to create 3D plots, we have to use the **Surface3d** custom model. For more details see: https://visjs.github.io/vis-graph3d/examples/graph3d/.

From the [Template App] you can copy and paste the needed files:
- AN_surface3d.py
- AN_surface3d.ts

## Plot Options
The options of the plot can be defined in AN_surface3d.ts.
### Default Options
```typescript
var OPTIONS = {
  width: '600px',
  height: '450px',
  style: 'surface',
  showPerspective: true,
  showGrid: true,
  keepAspectRatio: false,
  verticalRatio: 0.5,
  cameraPosition: {
    horizontal: -0.8,
    vertical: 0.4,
    distance: 2.4,
  }
}
```
### Custom Axis Labels
In order to define custom axis labels, add the corresponding properties to `var OPTIONS = {}`. For example:
```typescript
  xLabel: 'Beam Length [m]',
  yLabel: 'Excitation Frequency Ratio',
  zLabel: 'Normalized Deflection⋅r²'
```

### Custom Labels
One can also have custom labels
[[/images/custom_labels.png]]


## AN_surface3d.ts
### Overwrite Default Options
If 
```typescript
var OPTIONS = {
  width: '600px',
  height: '450px',
  style: 'surface',
  showPerspective: true,
  showGrid: true,
  keepAspectRatio: false,
  verticalRatio: 0.5,
  cameraPosition: {
    horizontal: -0.8,
    vertical: 0.4,
    distance: 2.4,
  }
}

export class Surface3dView extends LayoutDOMView {
  model: AN_Surface3d

  private _graph: vis.Graph3d

  initialize(): void {
    super.initialize()

    const url = "https://cdnjs.cloudflare.com/ajax/libs/vis/4.16.1/vis.min.js"
    const script = document.createElement("script")
    script.onload = () => this._init()
    script.async = false
    script.src = url
    document.head.appendChild(script)
  }

  private _init(): void {
    this._graph = new vis.Graph3d(this.el, this.get_data(), OPTIONS)

    this.connect(this.model.data_source.change, () => {
      this._graph.setData(this.get_data())
    })
  }
  
  get_data(): vis.DataSet {
    const data = new vis.DataSet()
    const source = this.model.data_source
    for (let i = 0; i < source.get_length()!-2; i++) {
      data.add({
        x: source.data[this.model.x][i],
        y: source.data[this.model.y][i],
        z: source.data[this.model.z][i],
      })
    }
    return data
  }

  get child_models(): LayoutDOM[] {
    return []
  }

  _update_layout(): void {
    this.layout = new LayoutItem()
    this.layout.set_sizing(this.box_sizing())
  }
}

export namespace AN_Surface3d {
  export type Attrs = p.AttrsOf<Props>

  export type Props = LayoutDOM.Props & {
    x: p.Property<string>
    y: p.Property<string>
    z: p.Property<string>
    data_source: p.Property<ColumnDataSource>
  }
}

export interface AN_Surface3d extends AN_Surface3d.Attrs {}

export class AN_Surface3d extends LayoutDOM {
  properties: AN_Surface3d.Props
  __view_type__: Surface3dView

  constructor(attrs?: Partial<AN_Surface3d.Attrs>) {
    super(attrs)
  }

  static __name__ = "AN_Surface3d"

  static init_AN_Surface3d() {
    this.prototype.default_view = Surface3dView

    this.define<AN_Surface3d.Props>({
      x:            [ p.String   ],
      y:            [ p.String   ],
      z:            [ p.String   ],
      data_source:  [ p.Instance ],
    })
  }
}
```

## main.py
In order to use the custom extension, you have to import the class in your main.py:
```python
from AN_surface3d import AN_Surface3d
```
Now you can define the 3D plot:
```python
plot_3D_source = ColumnDataSource(data=dict(x=[], y=[], z=[]))

x = np.arange(0, 300, 10)
y = np.arange(0, 300, 10)
xx, yy = np.meshgrid(x, y)
xx = xx.ravel()
yy = yy.ravel()

value = np.sin(xx / 50) * np.cos(yy / 50) * 50 + 50

plot_3D_source.data=dict(x=xx, y=yy, z=value)

surface = AN_Surface3d(x="x", y="y", z="z", data_source=plot_3D_source)
```