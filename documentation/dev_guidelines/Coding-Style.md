# directory names
use underscores `_` for blank spaces, e.g. Shock_Response_Spectra
do not use `-` or CamelCase style, e.g. Shock-Response-Spectra or ShockResponseSpectra

# main file structure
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


# global variables
no global keyword
use standard scope of python types (dict and list are basically global)
or ColumndDataSources when used in images


