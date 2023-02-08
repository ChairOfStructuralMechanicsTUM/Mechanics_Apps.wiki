This page lists the currently used versions of all software components needed for running the apps.

Some apps may need additional Python packages. Their version is not as important in these cases, we recommend the current Anaconda standard installation.

The versions listed below are the basic components of **all** apps and must therefore be followed. To install a specific version of a package, please use the follwing command:
```
conda install <PACKAGE>=<VERSION>
```

Important: the proper version of `nodejs` is not available in conda's standard channels. To install use 
```
conda install -c conda-forge nodejs=<VERSION>
``` 


---


## Bokeh version: 1.4.0
- Tornado: 6.0.3
- nodejs: 12.12.0


## Python version: 3.7

## Jinja2
Sometimes there's a problem with Jinja2, installing it to version 3.0.3 might help 
