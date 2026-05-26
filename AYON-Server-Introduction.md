AYON is a modular application built of two main parts.

* AYON server installed centrally for the whole studio
* AYON launcher running on each artist workstation

This page introduces the concepts of the AYON Server.

# Overview

AYON Server is the backend of your studio pipeline. It provides a database for all the metadata about the projects, users, versions, relationships, and all other pipeline-related information. It also provides a web-based user interface to allow for working with your published data or project structures, without having to install AYON desktop.

## AYON Context

The AYON Context is the fundamental locator that defines what you are currently working on within the AYON ecosystem. It is defined by three core components:

1. The [Project](https://help.ayon.app/en/help/articles/3030530-ayon-glossary#q207c8mylmy) Name.
2. The [Folder](https://help.ayon.app/en/help/articles/3030530-ayon-glossary#islxtspkbrk) Path (the asset or sequence location below your project).
3. The [Task](https://help.ayon.app/en/help/articles/3030530-ayon-glossary#l5ts8rbppye) Name (e.g., modeling, animation, lighting).

### Project

A project in AYON is the dedicated workspace that contains everything related to a specific production, including folders, tasks, work settings, configurations, published products, and scene files.

#### Library Project

Library projects are intended to store useful data, such as assets, that can be accessed and reused in other projects.

## Folder

The folder is the foundational component in AYON projects. Each Folder can have a type, which by default includes Episode, Sequence, Shot, and AssetBuild, but can be expanded to any type a project might require. Folders can be parented to each other, forming a hierarchy in the same way as directories on disk.

## Tasks

A task defines a work area for an asset where an artist can work in. For example asset _characterA_ can have tasks named modeling and rigging. Tasks also have types. Multiple tasks of the same type may exist on an asset. A task with type fx could for example appear twice as fx_fire and fx_cloth.

>[!Note]
> Without a task you cannot launch a host application.

## Product

Publishing any data from an AYON Folder (a shot, asset build, or any other type) results in a **Product**.

### Variant

Usually, a product needs to be created in multiple 'flavors'. A character might have multiple different looks, a model needs to be published in different resolutions, a standard animation rig might not be usable in a crowd system, and so on. Variants are here to accommodate all this variety that might be needed within a single asset.

#### Version

A numbered iteration of a given Product. Each Version has to contain at least one [representation](https://help.ayon.app/en/help/articles/3030530-ayon-glossary#p3k2dz5wty6).

##### Representation

Each published Product version can be made up of multiple representations. These represent the actual data on disk as it's extracted from the DCC.

# Server Configuration

This section provides information for configuring the AYON Server from scratch.

## Upload the Launcher

To upload a launcher into the AYON Server, do the following:

1. Go to the GitHub ayon-launcher releases page and download the launcher binaries (e.g., .exe for Windows, .tar.gz for Linux, .dmg for Mac). Releases may be found at https://github.com/ynput/ayon-launcher/releases. Download both the binary and the JSON manifest for each launcher.
2. Open your **AYON Server** in your browser.
3. Navigate to the **Bundles** tab in the **Studio Settings**.
4. Click **Upload Launcher** and select your downloaded launcher file.

For example, for the Ubuntu 20 v1.6.0 launcher, you will need to upload both the launcher and the manifest at the same time:

* AYON-1.6.0-linux-ubuntu20.tar.gz
* AYON-1.6.0-linux-ubuntu20.tar.gz.json

## Install Addons and Dependencies

### ayon-core Installation

The core addon logic (named ayon-core) is distributed as a .zip release package which contains the client code for your pipeline, DCC integrations, and publishing tools.

* **Addon Releases**: Addon packages are released on the [GitHub ayon-core Releases](https://github.com/ynput/ayon-core/releases) page. These official ZIP files are designed to be directly uploaded to your AYON server.
* **Third-Party Dependencies**: The core addon relies on image processing binaries like FFmpeg and OpenImageIO. These third-party tools are typically downloaded as a separate package creation step or part of a server addon.
* **Dependency Packages**: Client-side Python modules are not bundled inside the ayon-core repository itself. Instead, these are bundled into separate Dependency Packages built via the ayon-dependencies-tool, which must also be uploaded to your AYON Server to create a functioning pipeline bundle.

* **The AYON Launcher**: End-users do not download the core package directly. Instead, they use the _AYON Launcher_, a standalone desktop application. Once connected to your server, the launcher will automatically download and apply the correct ayon_core versions and dependency packages defined by your production bundle

To install the ayon-core Addon, do the following:

1. Go to the Gitlab ayon-core release page and download the __core-x.x.x.zip__ file. Releases may be found at _https://github.com/ynput/ayon-core/releases_. "x.x.x" in the filename is the version of the package (i.e. core-1.9.5.zip).
2. Open your **AYON Server** in your browser.
3. Navigate to the **Addons** tab in the **Studio Settings**.
4. Click **Upload Addons** and select your downloaded core-x.x.x.zip file.

# Resources

A video showing how to configure the AYON Server may be found [on YouTube](https://www.youtube.com/watch?v=kWXI955dmak)