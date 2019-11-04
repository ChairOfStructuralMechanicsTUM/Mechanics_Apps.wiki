The following file structure **must** be followed! Otherwise, the apps might run incorrectly or do not start at all.

<br>


We develop the apps in [directory format](https://docs.bokeh.org/en/latest/docs/user_guide/server.html#directory-format). 
A schematic description can be seen below <br>
[add picture]

The most important file is `main.py`. Here, you import all needed packages and actually build the layout of the app. <br>
Helper functions as `helpers.py` (or multiple helper files) are allowed, however you should comply to our naming conventions (see [here](Coding-Style#namingconvenctions)). <br>
Often you need to add images to the app. In order to be found by Bokeh, they must lie in the folder `/static/images`. Do not forget the `static` folder, this is an often made mistake! <br>
Sometimes (to hide objects in specific situations) you will also need the `templates` folder, which transfers the special CSS needed to the html page.





