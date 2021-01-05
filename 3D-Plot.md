In the following, we will present how to create 3D plots using Bokeh.

## Overwiew
- [Custom Extension](#Custom-extension)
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

## Custom Extension
Since Bokeh does not fully support 3D plots, it is necessary to extend Bokeh by creating custom user extensions. In order to create 3D plots, we have to use the **Surface3d** custom model. For more details see: https://visjs.github.io/vis-graph3d/examples/graph3d/.

### AN_surface3D.py
```python
from bokeh.core.properties import Instance, String
from bokeh.models import ColumnDataSource, LayoutDOM

# This defines some default options for the 3D plot 
DEFAULTS = {
    'width':          '600px',
    'height':         '450px',
    'style':          'surface',
    'showPerspective': True,
    'showGrid':        True,
    'keepAspectRatio': False,
    'verticalRatio':   0.5,
    'cameraPosition':  {
        'horizontal': -0.8,
        'vertical':    0.4,
        'distance':    2.55,
    }
}

class AN_Surface3d(LayoutDOM):

    __implementation__ = "AN_surface3d.ts"

    data_source = Instance(ColumnDataSource)

    x = String

    y = String

    z = String
```

### AN_surface3D.ts
```typescript
import {LayoutDOM, LayoutDOMView} from "models/layouts/layout_dom"
import {ColumnDataSource} from "models/sources/column_data_source"
import {LayoutItem} from "core/layout"
import * as p from "core/properties"

declare namespace vis {
  class Graph3d {
    constructor(el: HTMLElement, data: object, OPTIONS: object)
    setData(data: vis.DataSet): void
  }

  class DataSet {
    add(data: unknown): void
  }
}

// These options overwrite the default options set in AN_surface3D.py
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