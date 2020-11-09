Welcome to the dev guide !

## Technical sum up

DCS Liberation is coded in Python, with QT5 as UI framework.
It uses pyDCS to generate DCS World missions.

Before contributing to DCS Liberation, you should also maybe consider contributing to [PyDCS](https://github.com/pydcs/dcs), this is a great way to contribute indirectly to the project.

## Project history

DCS Liberation was a project started in 2018 by shdwp, original repo is still available here : https://github.com/shdwp/dcs_liberation

The original UI was different, and the mission generation process was different as well from version 2.0+

## Required tools

* [Python 3.8+](https://www.python.org/downloads/)
* A code Editor for Python. I recommend [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/#section=windows), you can add plugin for Lua.

When you install Python, make sure to install pip for dependencies management.

## Checkout the repository code with git

**Branches**
 
* **master** : Should be even with current release version
* **develop** : Current version being worked on, might be unstable

## Installing dependencies

Run

```pip install -r requirements.txt```

In order to install required Python dependencies.

## Running from sources

You can run DCS Liberation from source with this configuration: (Adapt it to your env)

![](https://imgur.com/oXRAZpz.png)

## Making a release

You can run create a release with this configuration:

![](https://imgur.com/k93bHfz.png)

## Pull requests

Please make a new branch from either develop or master, and make your pull requests to khopa/develop.




