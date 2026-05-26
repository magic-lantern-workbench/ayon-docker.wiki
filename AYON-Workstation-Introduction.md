AYON is a modular application built of two main parts.

* AYON server installed centrally for the whole studio
* AYON launcher running on each artist workstation

This page introduces the concepts of the AYON Worksation.

# Overview

To use AYON in production, the Launcher app should be installed on each artist workstation, whether that is in the studio or at home in case of a distributed workflow. Once started all of its tools are executed locally on the artist workstation.

# AYON Launcher Configuration

## Set Environment Variables

On the client/artist workstation, make sure that the following environment variables are set.

`````
AYON_LAUNCHER_STORAGE_DIR=$HOME/.local/share/AYON
AYON_SERVER_URL=http://<server_name>
`````

Change the "<server_name>" to the name of the AYON Server that will be utilized by the workstation.

## Workstation Launcher Installation

Instructions for installing a launcher may be found at [Installing AYON Launcher on User Machine](https://help.ayon.app/en/help/articles/4678978-installing-ayon-launcher-on-user-machine).

### Download Workstation Package

To obtain the workstation package, login to the AYON server using a browser. Then download the launcher package by clicking "Download Launcher" from the pull-down menu in the upper, right-hand corner of the WebUI (i.e. user icon). A page will be displayed where you can pick the workstation version you are interested in installing. The package will be downloaded when you select the version on this page.

### Ubuntu Installation

Extract the package using "tar -xzvf <package>". For example

`````
tar -xzvf ~/Downloads/AYON-1.6.0-linux-ubuntu20.tar.gz
`````

This will extract the launcher into the _AYON-1.6.0-linux-ubuntu20_ directory.

To run the application, execute the "_AYON-1.6.0-linux-ubuntu20/ayon_" application.

## Launcher Build Instructions

Documentation for building the launchers may be found at [AYON Launcher](https://docs.ayon.dev/docs/dev_launcher/).