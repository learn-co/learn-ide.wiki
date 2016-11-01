# Migrating to the Learn IDE 2.0 from version 1.x

There are just a couple of things to do before you install the IDE 2.0. You can also complete these steps after you've installed 2.0, but it will make a much smoother transition if it's done ahead of time.

## Uninstall the `integrated-learn-environment` package
  1. Launch your current version of the IDE
  2. Open the package manager:
    - Open Atom settings (via the application menu: `Atom > Preferences...`)
    - Select `Packages` from the left-hand menu
  3. Find the `integrated-learn-environment` package, and click `Uninstall`
  4. If for any reason this doesn't work, simply try disabling the package instead, which will suffice

## Uninstall the Learn IDE
This step is optional, but you can go ahead and uninstall your current version of the IDE however this is normall acheived on your operating system. Note that simply uninstalling the Learn IDE **does not** uninstall the `integrated-learn-environment` package, you must complete that step seperately.

## Install the Learn IDE 2.0
The preferred installation is to simply grab your platform's installer from https://learn.co/ide/download.

However, if you are looking for an alternative, you can build from source or select your preferred installer from the [latest release](https://github.com/learn-co/learn-ide/releases/current).

Further still, if you are currently an Atom user and would prefer not to install the Learn IDE as a seperate app, you can simply install the necessary packages to get up and running. You will need to disable Atom's `tree-view` package, and install both the `learn-ide` and the `learn-ide-tree` packages either through the GUI package manager or with `apm`.

