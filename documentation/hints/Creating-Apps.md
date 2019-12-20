If you have to create your first completely new app, you will find some guidance in this section. <br>

<!-- change template app link if merged to master -->
[Template App]: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps/tree/Template_App_ME/Template_App

---

### Quick Guide

- copy the [Template App] (file structure plus important models)
- delete stuff you don't need
- have a look at [Standard Elements](Standard-Elements) for more models

---

### Detailed Guide

#### general

In the [Template App] you will find the most used Bokeh models in our apps. Additionally, a detailed description of the file structures can be found. <br>

The basic files you will **always** need are
- main.py
- description.html

To provide a **good overview and structure** of your code, these files are suggested on top of the basic files:
- TA_constants.py
- TA_custom_class.py

If you need to include **images** into your app, build the folder
- /static/images

For **multi language support** you can add a .json file into this static folder.
- /static/strings.json

In case you want to **style models** like sliders or buttons, you might need a custom css style file:
- /templates/index.html
- /templates/styles.css


You will also find the classes for building an **SDOF system** if needed. Please use the classes located in the [Template App] and not the classes defined in the SDOF or other apps, since additional functionality is provided here.
- TA_Coord.py
- TA_Mass.py
- TA_Spring.py
- TA_Dashpot.py


#### minimum code philosophy

This does **not** mean to write as short code as possible. Use precise variable names, make use of comments, nicely layout your code. <br>
However, unused variables, imports, or whatsoever don't belong in the final version.

If you don't need some of the template files or folders, just delete them. At the latest when finalizing your app, delete unused files, imports, etc.

Also make sure to use as few attributes as possible. For example you can omit the `css_classes` in the slider definition, when you don't need custom styles. <br>
Additionally check the Bokeh references for attributes that fit your purpose before defining costum elements using CSS or JavaScript.


#### main.py structure

We suggest to use the code structure shown below. The template follows this rough subdivision of the main file.

<!-- 
suggested code structure in main -->


[[/images/main_file_structure.png]]
<!-- maybe as svg from bokeh plot -->

<br><br><br>

[Next page (Run Apps)](Run-Apps)