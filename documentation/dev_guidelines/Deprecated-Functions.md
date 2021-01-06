In this section we list deprecated functions and propose a possible replacement. <br>
If you encounter any deprecated function which is not listed here, feel free to contact your supervisor. <br>

---

## Bokeh functions


### Periodic Callback
old (deprecated in Bokeh 0.12.15):
```python
curdoc().add_periodic_callback(foo,100)
curdoc().remove_periodic_callback(foo)
```
- foo: callback function to execute periodically
- 100 milliseconds between each execution

new:
```python
callback_id = curdoc().add_periodic_callback(foo,100)
curdoc().remove_periodic_callback(callback_id)
```
- return callback ID to a new variable `callback_id`
- call remove function using the callback ID instead of callback function foo


### `legend` keyword
old (deprecated in Bokeh 1.4.0):
```python
plot.line(x='x',y='y', source=cds, color='#333333', legend='label')
```

new:
```python
plot.line(x='x',y='y', source=cds, color='#333333', legend_label='label')
```
Use `legend_label`, `legend_field` or `legend_group` explicitly.

### CoffeeScript
old (deprecated in Bokeh 1.4.0):
[CoffeScript](https://coffeescript.org/) code

new:
use JavaScript or Typescript


### function `from_py_func`
old (deprecated in Bokeh 1.1.0):
```python
def ticker_func(labels=index_obj):
            return labels.data[str(tick*100)]
fig.xaxis[0].formatter = FuncTickFormatter.from_py_func(ticker_func)
```
In the old version one could define a ticker function in Python. The function `from_py_func` automatically transferred it into JavaScript. <br>
Unfortunately, this function will be removed in future versions.

new:
```python
ticker_func_JS = """
            var idx = tick*100;
            return labels.data[idx.toString()]
        """
fig.xaxis[0].formatter = FuncTickFormatter(code=ticker_func_JS, args=dict(labels=index_obj))
```
Define the ticker function explicitly using JavaScript code. <br>
You can define Python objects which should be used in the JavaScript code by mapping them in the `args` dictionary.



---

## Python functions
Since the apps were originally developed using Python 2.7, maybe some old functions still exist. <br>
If you find any, please tell your supervisor and create a new branch fixing this issue.

### from __future__ import division
Not really deprecated but unnecessary in Python 3. <br>
Usually one can remove future imports since they were meant to smoothly transition from Python 2 to Python 3. In case of strange plotting behaviors it could be the case, that some former floor division (integer division) has now become a true division (float division) due to Python 3.
```python
# Python 2
5/2 = 2

# Python 3
5/2  = 2.5
5//2 = 2
```

### lambda function definition
old:
```python
lam_fun = lambda(x): (2*a*x)
```

new:
```python
lam_fun = lambda x: (2*a*x)
```

### __div__ definition
For custom division functionality in user defined classes (like in SDOF). <br>
In Python 2 only `__div__` was needed. In Python 3 you can define `__truediv__` and `__floordiv__`

old: 
```python
def __div__(self,a):
        return Coord(self.x/a,self.y/a)
```

new:
```python
def __truediv__(self,a):
        return Coord(self.x/a,self.y/a)
```

### print
In Python 2, `print` was a keyword. However in Python 3 it is a function `print()`. <br>

old
```python
print "Hello World!"
```

new
```python
print("Hello World!")
```

<br><br><br>

[Next page (3D Plot)](3D-plot)