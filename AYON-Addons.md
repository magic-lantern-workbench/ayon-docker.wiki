This page describes how install Addons to the AYON Server.

## Table of Contents
* [AYON Bundle Integration](#ayon-bundle-integration)
  * [Steps to Configure Addon Bundles](#steps-to-configure-addon-bundles)
  * [Activating the Bundle](#activating-the-bundle)
* [Addon File Location](#addon-file-location)
  * [Where physical files are located](#where-physical-files-are-located)
  * [Managing Addons via Web Interface](#managing-addons-via-web-interface)
* [ayon-core Addon](#ayon-core-addon)

# AYON Bundle Integration

To configure addon bundles in AYON, you use the Server web interface to group specific versions of your installed addons together.

## Steps to Configure Addon Bundles

1. **Open Bundle Settings**: Log into your AYON server web UI. Navigate to Studio Settings and select the Bundles tab.
2. **Create a New Bundle**: Click the Create button. Give your new bundle a clear, identifiable name.
3. **Select Add-on Versions**: You will see a list of all installed add-ons. For each add-on, click the dropdown menu and select the exact version you want to include in this bundle.
4. **Set the Launcher Version**: Choose the specific AYON Launcher desktop version that matches this bundle configuration.
5. **Save the Bundle**: Click the Save button to store your configuration.

## Activating the Bundle

Creating a bundle does not automatically deploy it to your users. You must promote it to an active status:

* **Production**: Mark the bundle as _Production_ to roll it out to the entire studio.
* **Staging**: Mark the bundle as _Staging_ to test it with a select group of users or projects before a full rollout.

# Addon File Location

When you install add-ons on a self-hosted AYON server using Docker, they are physically saved in the _addons_ directory of your server deployment.

The directory structure follows this format:
 * _addons/{addon_name}/{addon_version}/_

## Where physical files are located

**Docker Setup**: By default, files are mapped to the {ayon-docker-repo}/addons/ directory on your host machine. You can manage these files manually by uploading zipped add-ons or by using development folders.

**AYON Launcher (Clients)**: When users run the AYON Desktop app, it caches and stores the add-ons locally for offline capability and integrations.

* **Windows**: %LOCALAPPDATA%\Ynput\AYON
* **Linux**: ~/.local/share/AYON
* **macOS**: ~/Library/Application Support/AYON

## Managing Addons via Web Interface

Although physical files reside in the directory, addon versions and configurations are bundled and activated via the Studio "**Settings -> Addons**" pane.

# ayon-core Addon

The **ayon-core** addon is required in order to do anything with the AYON ecosystem (i.e workspace and server).

The core addon logic (named ayon-core) is distributed as a .zip release package which contains the client code for your pipeline, DCC integrations, and publishing tools.

* **Addon Releases**: Addon packages are released on the [GitHub ayon-core Releases](https://github.com/ynput/ayon-core/releases) page. These official ZIP files are designed to be directly uploaded to your AYON server.

* **Third-Party Dependencies**: The core addon relies on image processing binaries like FFmpeg and OpenImageIO. These third-party tools are typically downloaded as a separate package creation step or part of a server addon.

* **Dependency Packages**: Client-side Python modules are not bundled inside the ayon-core repository itself. Instead, these are bundled into separate Dependency Packages built via the ayon-dependencies-tool, which must also be uploaded to your AYON Server to create a functioning pipeline bundle. See [WizzerWorks ayon-core Dependencies](https://github.com/magic-lantern-workbench/ayon-dependencies-tool/wiki/ayon%E2%80%90core-Dependencies) for more information.

* **The AYON Launcher**: End-users do not download the core package directly. Instead, they use the _AYON Launcher_, a standalone desktop application. Once connected to your server, the launcher will automatically download and apply the correct ayon_core versions and dependency packages defined by your production bundle

To install the ayon-core Addon, do the following:

1. Go to the Gitlab ayon-core release page and download the __core-x.x.x.zip__ file. Releases may be found at _https://github.com/ynput/ayon-core/releases_. "x.x.x" in the filename is the version of the package (i.e. core-1.9.5.zip).
2. Open your **AYON Server** in your browser.
3. Navigate to the **Addons** tab in the **Studio Settings**.
4. Click **Upload Addons** and select your downloaded core-x.x.x.zip file.