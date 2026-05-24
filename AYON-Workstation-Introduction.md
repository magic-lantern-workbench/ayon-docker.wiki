AYON is a modular application built of two main parts.

* AYON server installed centrally for the whole studio
* AYON launcher running on each artist workstation

This page introduces the concepts of the AYON Worksation.

# Overview

To use AYON in production, the Launcher app should be installed on each artist workstation, whether that is in the studio or at home in case of a distributed workflow. Once started all of its tools are executed locally on the artist workstation.

# AYON Launcher Configuration

## Workstation Launcher Installation

Instructions for installing a launcher may be found at [Installing AYON Launcher on User Machine](https://help.ayon.app/en/help/articles/4678978-installing-ayon-launcher-on-user-machine).

## Server Launcher Installation

To add the AYON Launcher to your server so users can download it, you need to upload the installer files through the server's web interface.

### How to Upload the Launcher

To upload a launcher into the AYON Server, do the following:

1. Go to the GitHub ayon-launcher releases page and download the launcher binaries (e.g., .exe for Windows, .tar.gz for Linux, .dmg for Mac). Releases may be found at https://github.com/ynput/ayon-launcher/releases.
2. Open your AYON Server in your browser.
3. Navigate to the **Bundles & Addons** tab.
4. Click **Upload Launcher** and select your downloaded launcher file.

## Launcher Build Instructions

Documentation for building the launchers may be found at [AYON Launcher](https://docs.ayon.dev/docs/dev_launcher/).