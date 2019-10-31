list deprecated functions and its new versions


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




maybe include a folder where each used bokeh function per app is listed
-> faster to spot deprecated functions and replace them