Welcome to the dev guide !

## Technical sum up

DCS Liberation is coded in Python, with QT5 as UI framework.
It uses pyDCS to generate DCS World missions.

Before contributing to DCS Liberation, you should also maybe consider contributing to [PyDCS](https://github.com/pydcs/dcs), this is a great way to contribute indirectly to the project.

## Project history

DCS Liberation was a project started in 2018 by shdwp, original repo is still available here : https://github.com/shdwp/dcs_liberation

The original UI was different, and the mission generation process was different as well from version 2.0+

## Required tools

* [Python 3.8.1+](https://www.python.org/downloads/)
* A code Editor for Python. I recommend [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/#section=windows), you can add plugin for Lua.

When you install Python, make sure to install pip for dependencies management. This should come preinstalled.

## Checkout the repository code with git

**Branches**
 
* **master** : Should be even with current release version
* **develop** : Current version being worked on, might be unstable

The following instructions work for the git command line. If using the GitHub Desktop or `gh` tools, the steps will be the same but the exact commands will differ.

To get started with development, run:

```
git clone --recurse-submodules https://github.com/dcs-liberation/dcs_liberation.git
```

This will automatically check out the develop branch. The `--recurse-submodules` flag ensures that our local copy of `pydcs` (a dependency we use) is also checked out. It is also a good idea to configure `git pull` to automatically update submodules. To do this, run:

```
git config --global submodule.recurse true
```

## Creating a Python virtual environment

A Python virtual environment (virtualenv) is a local copy of the Python distribution for a specific project. This allows you to install the project dependencies local to the environment rather than globally on your system, which makes it easier to reset your environment if something goes wrong.

To create and use a virtualenv, run:

```
python -m venv env
.\env\Scripts\activate
pip install -r requirements.txt
pre-commit install
```

The first line creates the virtualenv to the directory `env`. The second line replaces the `python` for the current shell with the one in the virtualenv. The third line installs the project's dependencies. The final line installs the pre-commit hooks to run the auto-formatter on commit.

Whenever you open a new terminal, you'll need to re-run `.\env\Scripts\activate`.

If you're using PyCharm, you can configure the project to use your virtualenv in the project settings: ![virtualenv project settings](https://user-images.githubusercontent.com/315852/117738890-e6890800-b1b1-11eb-9eec-1796af594e79.png).

## Running from sources

You can run DCS Liberation from source with this configuration: (Adapt it to your env)

![](https://imgur.com/oXRAZpz.png)

## Making a release

https://github.com/Khopa/dcs_liberation/wiki/Release-process

## Pull requests

Please make a new branch from either develop or master, and make your pull requests to khopa/develop.

If you're new to GitHub, https://guides.github.com/introduction/flow/ and the other tutorials on that site may be helpful.


