The general workflow from after the successful installation to publishing a new app looks as follows: <br> 


01. The Language of everything (titles, explanations, comments in code, etc.) within the whole project is **English**!

01. Create a **new branch** for your task (new app or updating an existing app). Using [GitHub Desktop](Installation-Guide#installgithubdesktop), you can create a new branch by clicking on the middle tab which displays the current branch. Next to the filter/search bar you can find the button `New branch`. Type in your branch name - should be meaningful so others can understand its purpose - and you are safe to start. <br>
[[/images/github_desktop_create_new_branch.png|height=100px]]

01. Comply to the [Bokeh structure](Bokeh-Structure) and [coding style](Coding-Style) during your work!

01. Use the **same** name for the directory and the title of the app. The title of the app shall explain the mechanical content - not the method of visualization. (e.g. use "conservation of momentum" instead of "boat with three swimmers"). Due to the standard `curdoc().title = split(dirname(__file__))[-1].replace('_',' ').replace('-',' ')` at the end of every `main.py` file, the title displayed in the tab on top of the browser is set automatically. The title of the app displayed in the window itself can be more detailed but of course should be as **concise** as possible. <br>
[[/images/app_title_buckling.png|height=100px]]

01. For the description file, formulas can be added using the typical **LaTeX notation**, enclosed in double `$$` or `\[  \]`  for display mode and single `$` or `\(  \) ` for inline mode. Due to the [KaTeX](https://github.com/KaTeX/KaTeX) package, description files with LaTeX commands included in the main can be rendered correctly. For more information see the page about [LaTeX Support](LaTeX-Support). 

01. Apps that are not executable using `bokeh serve --show app_directory` should **not** be pushed to master. Also make sure that after refreshing the page, the app should load correctly again. See [this FAQ](FAQ#doesnotshowafterrefreshing).

01. If your app is completed **ask your supervisor** whether there are any additional improvements to be done or if the app is ready for publication.

01. After finalizing your app, please **merge the master branch into your branch** such that all updates made meanwhile on master are also present in your branch. This avoids possible merge conflicts. On GitHub Desktop go to the `Current Branch` tab, click on `Choose a branch to merge into your_branch`, select the master branch and `Merge master into your_branch`.  <br>
[[/images/github_desktop_merge_master.png|height=300px]]

01. Create a **pull request** and select reviewers (your supervisors and Francesca) if your app can be published. On GitHub Desktop click on `Create Pull Request` or use the shortcut `Ctrl+R`. On Github itself you can create a new pull request right next to the branch selection. <br>
[[/images/github_pr.png]]


<br><br><br>

[Next page (Bokeh Structure)](Bokeh-Structure)