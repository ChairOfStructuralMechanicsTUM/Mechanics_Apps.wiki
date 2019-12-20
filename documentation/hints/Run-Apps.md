

Assuming the Anaconda Navigator is already open, navigate to `Environments` on the left, left click on the green arrow of your active environment (usually `base (root)`), and select `Open Terminal`. 
Use `cd` to  navigate to the folder where you put the local repository, e.g. `cd Documents\GitHub\Mechanics_Apps`.

Then all what is needed to run the app is the command `bokeh serve --show Appname`.

[[/images/run_app_anaconda_terminal.png|height=250px]]

[[/images/run_app_anaconda_terminal_cd.png]]


Of course you can also start a terminal in your editor if it is supported. Below are screenshots from VS Code. Make sure to launch it via the Anaconda Navigator, otherwise you would have to define the correct Python paths manually so that the `bokeh` command can be found.


[[/images/run_app_vs_new_terminal.png|height=250px]]

[[/images/run_app_vs_terminal_cd.png]]

---

One can also run multiple apps at the same time in localhost using bokeh serve. As an example we call the SDOF, Bernoulli beam vibration, and tuned mass damper app. <br>
`bokeh serve --show .\SDOF\ .\Bernoulli_beam_vibrations\ .\Tuned_mass_damper\`



<br><br><br>

[Next page (Important Concepts)](Important-Concepts)