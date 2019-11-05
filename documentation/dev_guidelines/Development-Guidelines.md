<!-- main page of the dev guidelines -->

These are the development guidelines for programming new and updating existing apps in [our repository](https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps).

Make sure to **stay as close to these guidelines as possible**. Of course they are no fully binding rules, i.e. if you should code only at maximum 500 lines of code in one file, it does not matter if you reach 520 lines. However, exceeding this limit considerably should be avoided. This also counts for every other rule explained on the following pages.

At first, the [general workflow](General-Workflow) is presented. <br>
Then, the underlying [Bokeh structure](Bokeh-Structure) is investigated to see how you **MUST** structure your files in order that Bokeh can run an app properly. <br>
Secondly, we advise to comply to a specific [coding style](Coding-Style) such that a larger group of developers can understand each code of any app and is therefore capable to find and fix errors or adjust some functions in a short amount of time. <br>
Afterwards, some [standard elements](Standard-Elements) will be listed that arise repeatedly in several apps, such as masses or springs. <br>
Then, we focus on the [LaTeX support](LaTeX-Support) to be able to display mathematical symbols in familiar LaTeX style. <br>
Finally, we list [deprecated functions](Deprecated-Functions) since Bokeh is in constant development and some functions used frequently in our apps may have to be exchanged. 