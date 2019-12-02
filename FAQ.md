# FAQ - Frequently Asked Questions

This site lists frequently asked questions and gives solutions by a short description and/or related links to the dedidcated wiki pages. <br>
If your question does not appear here, feel free to contact your supervisor.

## Overview

### Installation
01. [How to install Bokeh?](#howinstallbokeh)
01. [Why do we have to use the Bokeh version defined in the versions overview?](#whyversionx)
01. [How to install missing packages?](#installmissingpackages)
01. [Changing the Bokeh version is not possible - what should I do?](#downgradingbokeh)
01. [I cannot choose version x.xx in Anaconda. How can I get it anyway?](#installversionx)
01. [After clicking on "Apply" in Anaconda, nothing happens. What should I do?](#applynotwork)

### Warnings and Errors
01. [How to load svg images?](#svgimage)
01. [When trying to run my app I get a ModuleNotFoundError. What does it mean?](#modulenotfound)
01. [VS Code keeps throwing warnings but the app runs as expected. Do I have to worry?](#vscodeproblems)
01. [My app works, but does not show after refreshing the page. What is the problem?](#doesnotshowafterrefreshing)

<!-- 01. [Callback function already removed] -->

---

<a name="howinstallbokeh"></a>

## How to install Bokeh?
We suggest to use Anaconda for this. See the [installation guide](Installation-Guide). 

<a name="whyversionx"></a>

## Why do we have to use the Bokeh version defined in the versions overview?
We always try to use the most recent Bokeh version available.
However, depending on the packages used in the apps and changes made in Bokeh, some apps might not run correctly anymore due to conflicts. 
Therefore, upgrading to newer versions also yields extra work to check every single app and guarantee its availability on the server. 
Since Bokeh publishes new releases relatively fast and sometimes severe changes are made (especially in bokehjs which we use for our custom LaTeX functionalities) it may take some time until an upgrade is justifiable. <br>
To ensure that testing of new or extended apps takes as little time as possible and runs smoothly, every developer should install the versions defined in our [version overview file](Current-Versions).

<!-- 
However, some packages needed for most of the apps do not run from Bokeh version 1.1.0 upwards. 
Additionally, we are using Python 2 for the programs, but Bokeh will drop Python 2 support for new versions. See [here](https://github.com/bokeh/bokeh/wiki/BEP-5:-Python-2-Support-Timeline) for details. -->

<a name="modulenotfound"></a>

## When trying to run my app I get a ModuleNotFoundError. What does it mean?
In case of a `ModuleNotFoundError` it might not be installed (anymore) in your Anaconda Environment. Just go to the Anaconda Navigator, search for the module that caused this error and install it like described in the [Installation Guide](Installation-Guide). <br>
Also have in mind the version of the module you are using! Sometimes older versions only work for Python 2 or a lower version of Python 3. <br>
Further it might also be possible that you just mistyped the module name. 

<a name="vscodeproblems"></a>

## VS Code keeps throwing warnings but the app runs as expected. Do I have to worry?
No, if everything runs as expected, you should be fine. VS Code often throws warnings and errors because it can't find a path or the used highlighter plug-in is not able to grasp special code. <br>
For example it could assume import errors when loading the custom LaTeX integration, assign errors when using `ColumnDataSources` or warn against the use of a double backslash `\\` which is needed in LaTeX strings.

<a name="doesnotshowafterrefreshing"></a>

## My app works, but does not show after refreshing the page. What is the problem?
Most likely some `ColumnDatasource` was not cleared as it is not instantiated in the main file.
Please have a look at the detailed description in (link).

<a name="svgimage"></a>

## How to load svg images?
Sometimes you may notice that pictures you want to include in your Bokeh plot do not appear. In case of svg images, you need to make sure that they contain the width and height attribute inside the svg tag at the beginning of your svg data. E.g. `<svg height="512pt" width="512pt" viewBox="-32 0 512 512" xmlns="http://www.w3.org/2000/svg">` <br>
The position of height and width inside this tag does not matter.

<a name="installmissingpackages"></a>

## How to install missing packages?
Anaconda -> Environments -> Dropdown `Not installed` -> search package <br>
Mark the box on the left, or right click for `Mark for specific installation version` and choose the version. <br>
Click on the green `Apply` button at the lower right. A new window opens. Wait until Anaconda has checked dependencies. Click on `Apply` in the new window and wait until the installation is finished. 

<a name="downgradingbokeh"></a>

## Changing the Bokeh version is not possible - what should I do?
If downgrading or upgrading the current installation of Bokeh in Anaconda is not possible, most likely other packages depend on the currently installed version. Try to remove them and start the downgrade or upgrade again. <br>
In most cases this issue is resolved by deleting `dask` (parallel Python module), which is not necessary for running Bokeh. You might also have to remove `dask-core` which in turn will remove several other packages like `scikit-image`. Therefore it is recommended to create a new Anaconda Environment (tab Environments, Create icon at the bottom) if you already use Anaconda for other projects.<br>
If the required version is not available, you might have to add other channels to Anaconda. See the [Anaconda Documentation](https://docs.anaconda.com/anaconda/navigator/tutorials/manage-channels/).

<a name="installversionx"></a>

## I cannot choose version x.xx in Anaconda. How can I get it anyway?
Go to `Environments` click `Channels` on the very top, `Add...` and copy the link to another Anaconda channel which provides this specific version. Finally confirm by pressing the enter key. <br>
Currently adding `conda-forge` might cause Anaconda to freeze. You can in general also install packages from a different channel using `conda install -c channelname packagename` in the terminal. This way, you don't have to add the whole channel. <br>
If you don't want the latest version, you can add the specific version number after the packagename. As an example for downloading and installing nodejs, version 12.12.0, from conda-forge use `conda install -c conda-forge nodejs=12.12.0`. <br>
To find a channel providing your desired version, search at https://anaconda.org/.

<a name="applynotwork"></a>

## After clicking on "Apply" in Anaconda, nothing happens. What should I do?
Usually a simple re-start of the Anaconda Navigator is enough to resolve this issue. <br>
If it still does not work, you might open a bug issue on [their Github page](https://github.com/Anaconda-Platform/anaconda-project/issues). 


