# FAQ - Frequently Asked Questions

list frequently asked questions and give solution by a short description and/or related links to the dedidcated wiki pages

## How to install Bokeh?
We suggest to use Anaconda for this. See the [installation guide](Installation-Guide). 

## Why do we have to use Bokeh version 1.0.2?
We are aware that newer Bokeh versions exist.
However, some packages needed for most of the apps do not run from Bokeh version 1.1.0 upwards. 
Additionally, we are using Python 2 for the programs, but Bokeh will drop Python 2 support for new versions. See [here](https://github.com/bokeh/bokeh/wiki/BEP-5:-Python-2-Support-Timeline) for details.

## My app works, but does not show after refreshing the page. What is the problem?
Most likely some `ColumnDatasource` was not cleared as it is not instantiated in the main file.
Please have a look at the detailed description in (link).

## How to install missing packages?
Anaconda -> Environments -> Dropdown `Not installed` -> search package
Mark the box on the left or right click for `Mark for specific installation version` an choose the version.
Click on the green `Apply` button at the lower right. A new window opens. Wait until Anaconda has checked dependencies. Click on `Apply` in the new window and wait until the installation is finished. 

## Downgrading Bokeh is not possible - what do I do?
If downgrading the current installation of Bokeh in Anaconda is not possible, most likely other packages depend on the newer version.
In most cases this issue is resolved by deleting dask (parallel Python module), which is not necessary for running Bokeh.
If the needed lower version is not available, you might have to add other channels to Anaconda. See (link)


## I cannot choose version x.xx in Anaconda. How can I get it anyway?
Go to `Environments` click `Channels` on the very top, `Add...` and copy the link to another Anaconda channel which provides this specific version.

## Module not found
not installed -> go to Anaconda Navigator 

