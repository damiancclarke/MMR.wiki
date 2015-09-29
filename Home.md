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

This page contains all source code and data, as well as the full evolution of the source code for the paper "Assessing Plan B: The Effect of the Morning After Pill on Children and Women".  Below, details are provided regarding replicating tables and figures, accessing data, and running the source code to generate the entire project.  If you are interested in this code but are not familiar with github, further details are provided below.  If you are familiar with github, simply clone this repository, and refer to the specific instructions for your operating system (Unix, Windows, or Mac) provided at right.  If you are interested in examining particular source files, these can also be downloaded individually on the [Source page](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) of this site.  

The [Source page](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) contains the final versions of all code which has produced the results contained in the paper.  However, if you are interested in earlier versions of any particular script, these can be found by clicking on the script, and then on the history button at the top right hand side of the script.  This allows you to see all prior versions of the code (for example, [here](https://github.com/damiancclarke/morning-after-pill/commits/master/Source/Births/BirthEstimates.R)), as well as compare the final version and prior versions side by side.
***



<a name="code" />
## Code and Data

This paper is created using the following [data](https://github.com/damiancclarke/morning-after-pill/tree/master/Data) and [source code](https://github.com/damiancclarke/morning-after-pill/tree/master/Source).  This code runs analysis using the data, and produces tables and figures, which are then incorporated into a final LaTeX document.  The data used in the code of this paper is stored in the following folders:

              Data Location  | Description
              -------------- | --------------
               Nacimientos   | Microdata recording births
               Deaths        | Microdata recording fetal deaths
               Population    | Female population by age and area
               Comunas       | Municipal-level controls
               PAE           | Data on morning after pill availability
               Alcaldes      | Data on characteristics of mayors

This code to produce this paper was mainly written in R and LaTeX (which can be downloaded for free), with a small number of Stata and Python scripts also used.  These scripts to analyse data are located in the following subfolders of the [Source](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) folder:

              Code Location  | Description
              -------------- | --------------
               Births        | Generates birth data and estimates tables 2,5,7,9 and figures 5-6.
               Deaths        | Generates fetal death data and estimates tables 3,5 and 8.
               HumanCap      | Generates mother/child characteristic data and estimates tab 4.
               placebo       | Generates placebo data (birth and deaths) and estimates table 6.
               Summary       | Generates summary statistics table 1, and figures 1,2,3,7 and 8.

Each file automatically exports figures and tables as .eps files (figures), and .tex files (tables) into the folders [Figures](https://github.com/damiancclarke/morning-after-pill/tree/master/Figures) and [Tables](https://github.com/damiancclarke/morning-after-pill/tree/master/Tables) respectively.  These can be run one-by-one in R if individual tables and images are desired.  The sections below provide specific instructions depending on the operating system used.  In these sections, I assume that you have git installed to download this Repository to your system.  If you prefer to download a zip file without using git, please refer to the section: <a href="#FTP">Downloading a zip file and running by hand</a>.
***



<a name="unix" />
## Replicating the paper on Unix systems

On a Unix machine, this paper can be entirely reproduced by typing the following three lines at the command line: 

```Shell
git clone https://github.com/damiancclarke/morning-after-pill.git 
cd Paper
make
```

This will run the entire set of analysis code contained in the [Source](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) file, and then compile the final pdf document using the results produced by these scripts.  In order to run all the code, it is assumed that you have git, make, R, LaTeX and Stata installed.  If this is not the case, the first four of these can be installed for free at the command line (on Ubuntu) by typing:

```Shell
sudo apt-get install r-base r-base-dev texlive-full git
```

Stata, unfortunately, is not free software.  If you do not have access to Stata, you can replace the line which says `make` above with `make nostata`.   This will allow you to  replicate the entire paper, with the exception of table 4.
***



<a name="windows" />
## Replicating the paper on Windows

For Windows users who have git and make installed (or who wish to download [git](https://git-scm.com/download/win) and [make](http://gnuwin32.sourceforge.net/packages/make.htm)), similar steps to the <a href="#unix">Unix</a> directions can be followed using the Windows command prompt.  However, it is likely easier to follow the steps below:

1. Download the full zipped folder located on the web at ftp://107.182.225.151/
1. Open this file, and double click on the file `replicate.bat`

This .bat (batch) file simply runs all the source code to produce tables and figures, and then, once these have been produced, compiles the final LaTeX file to create the paper.

In order to run all the code, it is assumed that you have R, LaTeX and Stata installed on Windows.  If this is not the case, [R](https://cran.r-project.org/bin/windows/base/) and [LaTeX](http://www.tug.org/protext/) can be installed for free at the hyperlinks provided here.  Stata, unfortunately, is not free software.  If you do not have access to Stata, rather than clicking on `replicate.bat` in point 2 above, click on `replicateNoStata.bat`.   This will allow you to replicate the entire paper, with the exception of table 4.
***



<a name="mac" />
## Replicating the paper on Mac

On an OS-X operating system, this paper can be reproduced using the terminal.  In order to do so, open a terminal window (located in the folder /Applications/Utilities), and type the following three lines:

```Shell
git clone https://github.com/damiancclarke/morning-after-pill.git 
cd Paper
make
```

This will run the entire set of analysis code contained in the [Source](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) file, and then compile the final pdf document using the results produced by these scripts.  In order to run all the code, it is assumed that you have [git](http://git-scm.com/download/mac), [make](https://itunes.apple.com/en/app/xcode/id497799835?mt=12), [R](https://cran.r-project.org/bin/macosx/), [LaTeX](https://tug.org/mactex/) and Stata installed.  If this is not the case, these must be installed.  The first four of these programs can be downloaded for free from the hyperlinks provided in the previous sentence. Stata, unfortunately, is not free software.  If you do not have access to Stata, you can replace the line which says `make` above with `make nostata`.   This will allow you to  replicate the entire paper, with the exception of table 4.
***



<a name="FTP" />
## Downloading a zip file and running by hand

If you prefer to simply download a zipped file and then run individual scripts by hand using R, Stata and LaTeX, the full (zipped) file including data and code is located on the web at: [ftp://107.182.225.151/](ftp://107.182.225.151/).  This file should be downloaded, unzipped, and saved in an accessible place on your computer.  All relevant scripts are provided in the "Source" subfolder.  These scripts can then be run in any order depending on what tables or figures are desired.  Nothing needs to be changed in these scripts, however it is assumed that you run them (for R and Stata) from within the main project directory.  For example, if you have unzipped the file and saved it as `c/morning-after-pill`, then in R, a particular script can be run as:
```R
setwd('c/morning-after-pill')
source('./Source/Births/BirthEstimates.R')
```
or in Stata as:

```Stata
cd "c/morning-after-pil"
do "./Source/HumanCap/composition.do"
```
***
