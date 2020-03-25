# Introduction
This guide will in detail describe how to set up all required programms to run Bokeh and being able to start programming apps. <br>


## General Information
<!-- Currently we use `Bokeh version 1.0.2` and `Python 2.7`. -->
The current versions of Bokeh and Python which are used for the apps can be found [here](Current-Versions).

In summary these three components are important to work on the Mechanics Apps:
<table>
    <col width="50%">
    <col width="50%">
    <tbody>
        <tr align="left">
            <td> <strong>Python/Bokeh</strong> </td>
            <td> tools for managing required packages <br>
                 e.g. Anaconda, pip, ... </td>
        </tr>
        <tr align="left">
            <td> <strong>Development environment</strong> </td>
            <td> tools for efficient coding <br>
                 e.g. Spyder, VS Code, Notepad++, and many more </td>
        </tr>
        <tr align="left">
            <td> <strong>GitHub-Link</strong> </td>
            <td> locally manage the repository <br>
                 e.g. GitHub Desktop </td>
        </tr>
    </tbody>
</table>
If you already have some preferred set-up, feel free to use it, as long as it matches the requirements. <br>
For a detailed description on what and how to install everything needed for you to start developing the apps, please continue reading.

---
<br>

### Recommended Software
- [Anaconda](https://www.anaconda.com/)
- [Spyder](https://docs.spyder-ide.org/index.html) or [VS Code](https://code.visualstudio.com/)  (also available in Anaconda)
- [GitHub Desktop](https://desktop.github.com/) (only for Windows and Mac)
<!-- make a table out of it; pictures on top, names at the bottom, both linked -->

<br><br>

> #### step 1: download Anaconda
You can download Anaconda from their [official page](https://www.anaconda.com/distribution/). <br>
Make sure that you choose the correct [Python version](Current-Versions) of Anaconda!

Depending on your system architecture either use the 64-bit or 32-bit variant. Usually nowadays every modern computer uses 64-bit. If you are not sure which architecture your computer uses, have a look at the settings of your installed operating sytem. <br>
For Windows you can find this info here: <br>
*Windows 7:* &nbsp; Start -> Computer (right click) -> Properties <br>
*Windows 10:* Start -> Settings -> System -> Info

<!-- If you already have an installed Python 3 version of Anaconda, jump to (link). -->

<br><br>

> #### step 2: install the correct Bokeh version
If you have successfully downloaded and installed Anaconda, open the Anaconda Navigator.
Go to the tab `Environments` on the left. Now search for Bokeh in the search field `Search Packages` on the top center.
In case it does not show up in the list below, you might have to switch to `Not installed` or `All` in the drop-down menu.

[[/images/install_anaconda_bokeh.png]]

Since we need a specific version of Bokeh, right click on the box on the left next to the Bokeh name, select `Mark for specific installation version` and choose the [currently used Bokeh version](Current-Versions).

[[/images/install_anaconda_bokeh_version102.png|height=300px]]


Click on the green `Apply` button at the lower right. A new window opens. Wait until Anaconda has checked dependencies. Click on `Apply` in the new window and wait until the installation is finished. 
If you get dependency errors which cannot be resolved, you might have to remove the `dask` package before. Simply search for `dask`, select it in the upcoming list, click on the box to the left and choose `Mark for removal`. Then click on the green `Apply` again. To abort, click the red `Clear` button at the lower right.

If this selection is grayed out, please close and start Anaconda again.

You can also use the Anaconda prompt and type in `conda install packagename=1.2` to install `packagename` in version `1.2`.

It is also possible that you might have to remove some packages like `dask` and `dask core` if switching the version fails. See the [FAQ](FAQ) for this problem.


<br><br>

> #### step 3: install nodejs and tornado
`nodejs` and `tornado` are packages for network applications which is crucial for using Bokeh. It can be installed the same way as described above, just search for their respective names instead of Bokeh.
Please do not install the latest version but the versions defined [here](Current-Versions).
If the required nodejs version is not available in the Anaconda Navigator, use the command `conda install -c conda-forge nodejs=version` in the Anaconda prompt.

<br><br>

> #### step 4: install your favorite IDE
Any IDE (<strong>i</strong>ntegrated <strong>d</strong>evelopement <strong>e</strong>nvironment) which can highlight Python code is ok.
Our suggestion is to use either Spyder or VS Vode, which are both available to install and launch in Anaconda Navigators `Home` section.
This way, you don't have to care about setting correct paths to your underlying Python version.

[[/images/install_anaconda_launch_ide.png|height=250px]]


<br><br>

<a name="installgithubdesktop"></a>

> #### step 5: install GitHub Desktop
Before installing GitHub Desktop, you need an account for GitHub. You can easily create one [here](https://github.com/join). Also make sure to have access to the [Mechanics Apps Repository](https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps). 

You can download GitHub Desktop from their [official page](https://desktop.github.com/). GitHub also offers a short [installation guide](https://help.github.com/en/desktop/getting-started-with-github-desktop/installing-github-desktop) for this program.


After the successful installation, you can sign in with your GitHub credentials (Username and Password). 
You also might have to grant access in your [GitHub settings](https://github.com/settings/applications), tab `Authorized OAuth Apps`.

Finally, you can now click on `File` in the GitHub Destkop application, `Clone repository ...` (or use the shortcut `Ctrl+Shift+O`), select the tab `URL` in the new opened window and copy the link to the Mechanics Apps repository: https://github.com/ChairOfStructuralMechanicsTUM/Mechanics_Apps <br>
Change the path of the location where you want to build the repository locally on your computer. Usually you can keep the default path which is `C:\Users\UserName\Documents\GitHub`.

[[/images/github_desktop_clone_rep.png]]



Congratulations! You have now installed all important programms and packages to start coding. See [this page](Run-Apps) to learn how to locally run a Bokeh app. 


<br><br><br>

[Next page (Development Guidelines)](Development-Guidelines)
