**Maternal Education and Maternal Mortality: Replication Code (Bhalotra and Clarke)**

![MMR Education](https://github.com/damiancclarke/MMR/blob/master/Results/graphs/countries.png)

1. <a href="#intro">Introduction to this wiki</a>
1. <a href="#code">Code and data</a>
1. <a href="#unix">Replicating the paper on Unix systems</a>
1. <a href="#windows">Replicating the paper on Windows</a>
1. <a href="#mac">Replicating the paper on Mac</a>
1. <a href="#FTP">Downloading a zip file and running by hand</a>




<a name="intro" />
## Introduction to this wiki

This page contains all source code and data, as well as the full evolution of the source code for the paper "Maternal Education and Maternal Mortality: Evidence from a Large Panel and Various Natural Experiments".  Below, details are provided regarding replicating tables and figures, accessing data, and running the source code to generate the entire project.  If you are interested in this code but are not familiar with github, further details are provided below.  If you are familiar with github, simply clone this repository, and refer to the specific instructions for your operating system (Unix, Windows, or Mac) provided at right.  If you are interested in examining particular source files, these can also be downloaded individually on the [Source page](https://github.com/damiancclarke/MMR/tree/master/Do) of this site.

The [Source page](https://github.com/damiancclarke/MMR/tree/master/Do) contains the final versions of all code which has produced the results contained in the paper.  However, if you are interested in earlier versions of any particular script, these can be found by clicking on the script, and then on the history button at the top right hand side of the script.  This allows you to see all prior versions of the code, as well as compare the final version and prior versions side by side.
***



<a name="code" />
## Code and Data

This paper is created using Barro-Lee, DHS and World Bank data.  This raw data is contained in a zipped folder on the [main](https://github.com/damiancclarke/MMR) page of this repository.  The World Bank data has been downloaded from the [World Bank Data Bank](http://databank.worldbank.org/data/home.aspx) and Barro-Lee data was downloaded from the [Barro-Lee website](http://www.barrolee.com/data/dataexp.htm).  DHS data has been formatted from the IR (individual recode) files for all years for each of Kenya, Nigeria and Zimbabwe.  These files are available in the zipped data folder.  These IR files were downloaded from the publicly available [DHS website](http://dhsprogram.com/data/).  A script and documentation is available on [my website](https://sites.google.com/site/damiancclarke/computation#TOC-The-Demographic-and-Health-Surveys) which allows you to download all country DHS data automatically.

Source code is all available in the [following folder](https://github.com/damiancclarke/MMR/tree/master/Do). This code runs analysis using the data described above, and produces tables and figures, which are then incorporated into a final LaTeX document. 

Cross country data and results are created using two source files: setupMMR.do and analysisMMR.do, and natural experiment code is run using setupExperiments.do and naturalExperiments.do.  Each file automatically exports figures and tables as .eps files (for figures), and .tex files (for tables) into the [graphs](https://github.com/damiancclarke/MMR/tree/master/Results/figures) and [tables](https://github.com/damiancclarke/MMR/tree/master/Results/tables) subfolders of [Results](https://github.com/damiancclarke/MMR/tree/master/Results) respectively.  These can be run one-by-one if individual tables and images are desired.  The sections below provide specific instructions depending on the operating system used.  In these sections, I assume that you have git installed to download this Repository to your system.  If you prefer to download a zip file without using git, please refer to the section: <a href="#FTP">Downloading a zip file and running by hand</a>.
***



<a name="unix" />
## Replicating the paper on Unix systems

On a Unix machine, this paper can be entirely reproduced by typing the following two lines at the command line: 

```Shell
git clone https://github.com/damiancclarke/MMR.git 
make
```

This will run the entire set of analysis code contained in the [Do](https://github.com/damiancclarke/MMR/tree/master/Do) file, and then create final tables, and compile the final pdf document using the results produced by these scripts.  In order to run all the code, it is assumed that you have git, make, Python, LaTeX and Stata installed.  If this is not the case, the first four of these can be installed for free at the command line (on Ubuntu) by typing:

```Shell
sudo apt-get install texlive-full git
```

***



<a name="windows" />
## Replicating the paper on Windows

For Windows users who have git and make installed (or who wish to download [git](https://git-scm.com/download/win) and [make](http://gnuwin32.sourceforge.net/packages/make.htm)), similar steps to the <a href="#unix">Unix</a> directions can be followed using the Windows command prompt.  However, it is likely easier to follow the steps below:

1. Download the full zipped folder located on the web at ftp://107.182.225.151/
1. Open this file, and double click on the file `replicate.bat`

This .bat (batch) file simply runs all the source code to produce tables and figures, and then, once these have been produced, compiles the final LaTeX file to create the paper.

In order to run all the code, it is assumed that you have Stata, LaTeX and Python installed on Windows.  If this is not the case, [Python](https://www.python.org/downloads/) and [LaTeX](http://www.tug.org/protext/) can be installed for free at the hyperlinks provided here.  Stata, unfortunately, is not free software, however if you do not have access to Stata, log files of all results are provided in [log](https://github.com/damiancclarke/MMR/tree/master/log).
***



<a name="mac" />
## Replicating the paper on Mac

On an OS-X operating system, this paper can be reproduced using the terminal.  In order to do so, open a terminal window (located in the folder /Applications/Utilities), and type the following two lines:

```Shell
git clone https://github.com/damiancclarke/MMR.git 
make
```

This will run the entire set of analysis code contained in the [Do](https://github.com/damiancclarke/MMR/tree/master/Do) file, and then compile the final pdf document using the results produced by these scripts.  In order to run all the code, it is assumed that you have [git](http://git-scm.com/download/mac), [make](https://itunes.apple.com/en/app/xcode/id497799835?mt=12), [Python](https://www.python.org/downloads/), [LaTeX](https://tug.org/mactex/) and Stata installed.  If this is not the case, these must be installed.  The first four of these programs can be downloaded for free from the hyperlinks provided in the previous sentence. Stata, unfortunately, is not free software, however if you do not have access to Stata, log files of all results are provided in [log](https://github.com/damiancclarke/MMR/tree/master/log)
***



<a name="FTP" />
## Downloading a zip file and running by hand

If you prefer to simply download a zipped file and then run individual scripts by hand using Stata, Python and/or LaTeX, the full (zipped) file including data and code is located on the web at: [ftp://107.182.225.151/](ftp://107.182.225.151/).  This file should be downloaded, unzipped, and saved in an accessible place on your computer.  All relevant scripts are provided in the "Do" subfolder.  These scripts can then be run in any order depending on what tables or figures are desired.  Nothing needs to be changed in these scripts, however it is assumed that you run them (for Python and Stata) from within the main project directory.  For example, if you have unzipped the file and saved it as `C:\MMR`, then in Stata, a particular script can be run as:
```Stata
cd "C:\MMR"
do "./Do/setupExperiments"
```
or in Python as:

```shell
python MMRtabs.py
```
***
