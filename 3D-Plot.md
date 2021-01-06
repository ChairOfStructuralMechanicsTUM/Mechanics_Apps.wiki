[Template App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/master/Template_App
In the following, we will present how you can create 3D plots using Bokeh.

Since Bokeh does not fully support 3D plots, it is necessary to extend Bokeh by creating custom user extensions. In order to create 3D plots, we have to use the **Surface3d** custom model. For more examples see: https://visjs.github.io/vis-graph3d/examples/graph3d/.  

From the [Template App] you can copy and paste the needed files:
- AN_surface3d.py
- AN_surface3d.ts

## Overwiew
- [Options](#Options)
    - [Some Basic Options](#Some-basic-options)
    - [Custom Axis Labels](#Custom-Axis-Labels)
    - [Custom Value Labels](#Custom-value-labels)
    - [Fixed Axes](#Fixed-axes)
- [Structure of the Code](#Structure-of-the-code)
- [Create 3D Plot in main](#Create-3D-plot-in-main)

## Options
Options can be used to customize the graph and can be defined in AN_surface3d.ts:
```typescript
var OPTIONS = {}
```
For a detailed description of all options, see https://visjs.github.io/vis-graph3d/docs/graph3d/. In the following, we will give a short overview over the most important ones.

### Some Basic Options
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

### Custom Value Labels
One can also define custom value labels:
```typescript
  xValueLabel: function(value: number) {
    return value / 5 + 'L'
  }
```
[[/images/custom_labels.png|width=500px]]

### Fixed Axes
By default, the axes are set to the maximum or minimum value in the data set. You can also set the limits by adding the following code:
```typescript
  zMax: 0.1,
  zMin: -0.1,
```

## Structure of the Code
This section is supposed to help you to get a better understanding of how AN_surface3d.ts is structured.

Create a new graph with the given data and the defined options:
```typescript
    this._graph = new vis.Graph3d(this.el, this.get_data(), OPTIONS)
```
Set a listener that updates the graph whenever the data changes:
```typescript
    this.connect(this.model.data_source.change, () => {
      this._graph.setData(this.get_data())
    })
  }
```
This function is called, whenever the data has a change. It reads the data from the Bokeh data source and adapts it to the DataSet format:
```typescript
  get_data(): vis.DataSet {
    const data = new vis.DataSet()
    const source = this.model.data_source
    for (let i = 0; i < source.get_length()!; i++) {
      data.add({
        x: source.data[this.model.x][i],
        y: source.data[this.model.y][i],
        z: source.data[this.model.z][i],
      })
    }
    return data
  }
```





## Create 3D Plot in main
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
