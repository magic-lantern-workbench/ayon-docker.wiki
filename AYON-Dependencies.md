This page describes how to add dependencies for specific Addons.

Dependency packages are essential in bundles as they include the necessary Python dependencies for the addons' client code to function properly. Essentially there are two ways to obtain dependency packages:

1. Generic Dependency Packages
2. Custom Dependency Packages

# Get a Generic Dependency Package

A generic dependency package is shipped with the AYON pipeline releases. To obtain it, you need to update your pipeline to the latest release. After updating, you can select the new dependency package within your bundle configuration.

# Build and Upload a Custom Dependency Package

You can build a dependency package yourself for a particular bundle using the [ayon-dependencies-tool](https://github.com/ynput/ayon-dependencies-tool). Concise information on how to build a custom dependency package can be found on the [Magic Lantern Workbench ayon-dependencies-tool](https://github.com/magic-lantern-workbench/ayon-dependencies-tool/wiki) wiki.

For a step-by-step guide, see: [What are dependency packages and how to update them?](https://community.ynput.io/t/what-are-dependency-package-and-how-to-update-them/1991).

## Addon Dependencies

The _ayon-dependencies-tool_ will automatically figure out the bundle addon's dependencies. It will build a **.zip** package and install them into the server based on variables set in **.env**.

### ayon-core Dependencies

