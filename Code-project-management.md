# Managing Python and Bash code projects for data analysis

Code is often much easier to develop and test locally, where you can install and run any software you want. This workflow sets things up so that you develop code locally and then run it on a TACC resource like Lonestar 6. By working locally, you can use an integrated development environment (IDE) to help you develop your code. It can make a lot of things easier with features like checking your code syntax and looking up documentation for you. 

Part of the workflow is setting up a Python package that can quickly be installed anywhere you want. All the code will be tracked on GitHub, so you'll always be able to look up what changes have been made and when; this can be really useful during large analysis projects like fMRI data analysis, which can take a long time. This also makes code easy to share, so that you can invite other people to contribute code or give feedback.

## Initial setup

* First, create a new repository on GitHub. This can be either under your personal account or under the lab's prestonlab organization. Choose to add a README file; this is a good place to put basic documentation for your project. You may also want to specify a .gitignore file template. The .gitignore file specifies files that you don't want to track using GitHub. Often there are temporary files or local configuration files that you don't want to include in your repository. GitHub has nice templates for different programming languages that you can select.
* Download an IDE (integrated development environment) like PyCharm or Visual Studio to whatever local computer you're working on. These programs usually have free licenses for people who sign up with a .edu email address.
* Get a clone of the repository you made on GitHub (you can do this through PyCharm if you link your GitHub account, and Visual Studio may have a similar tool).
* Install Python. A simple way to do this is by going to `python.org` and downloading an installer for your operating system. A good rule of thumb is to use the previous version of Python. For example, if the most recent version is 3.11, install 3.10.
* Set up a Python environment. First, check that you're running the version of python that you expect, by running `python --version`. If that looks right, then change directory to the main directory of your local clone of your repository. Then run `python -m venv venv` to create a Python virtual environment. You only need to create it once. To activate the environment, run `. venv/bin/activate`. To deactivate it, run `deactivate`.
* Set up any dependencies by defining them in a `pyproject.toml` file at the base of your repository. See [Sardonyx](https://github.com/prestonlab/sardonyx) for an example of this. You can copy the `pyproject.toml` and `setup.py` files from that to get started. Edit them for your project (e.g., update the project description, authors list, and dependencies). Don't worry if you don't know yet what dependencies you need; you can always edit this later. See [Setuptools](https://setuptools.pypa.io/en/latest/userguide/index.html) for details.
* Install your project by running `pip install -e .`. This will install any dependencies you listed in the `pyproject.toml` file. You'll re-run this any time you add new package files or scripts. There isn't really anything to install yet, though. See the next section for recommendations on how to organize your code.

## Developing code

There are three general ways to write Python code:
* Scripts to be called from the command line. You probably already use some scripts that are written in Python (for example, launch is a Python program). If you're running some analysis on a cluster like Lonestar 6, you probably need to write a script.
* Notebooks that are run using Jupyter/Jupyter Lab. This is a good way to explore and visualize data. It's also a great way to handle the "last mile" of analysis, where you've already done most of the computation necessary and just want to do things like run statistical tests and make figures for presenting your results.
* Libraries that contain Python functions and classes. A good rule of thumb is that any code that's used multiple times should be in a function, and generally functions should be placed in libraries for easy reuse. This allows you to write a function once and call it from multiple scripts or notebooks. Once you set up a package, you can call functions in your library just like you do from third-party libraries, using commands like `from mypackage import library; result = library.myfunction(x, y, z)`.

Here's a structure that has worked well for multiple projects:

```bash
├── LICENSE
├── README.md
├── bin [optional]
│   └── myproject-script1
│   └── myproject-script2
├── jupyter
│   └── mynotebook1.ipynb
├── pyproject.toml
├── setup.py [optional]
├── src
│   ├── myproject
│   │   ├── __init__.py
│   │   ├── mymodule1.py
│   │   ├── mymodule2.py
├── venv
```

The `pyproject.toml` file gives metadata about the project and specifies how to install it. For example:

```bash
[project]
name = "myproject"
description = "MyProject: A sentence about what this project is designed to do."
version = "0.0.1"
readme = "README.md"
requires-python = ">=3.8"
license = {file = "LICENSE"}
authors = [
    {name = "Firstname Lastname", email = "myemail@example.com"}
]
keywords = ["keyword1", "keyword2", "etc."]
classifiers = [
    "Programming Language :: Python :: 3",
    "License :: OSI Approved :: GNU General Public License v3 or later (GPLv3+)",
    "Operating System :: OS Independent"
]
urls = {project = "https://github.com/prestonlab/myproject"}
dependencies = [
    "numpy",
    "pandas"
]

[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"
```

If you will be writing Bash scripts also, you can include a `bin` subdirectory to hold the scripts and a `setup.py` file to indicate how to install them. This example file will install any scripts starting with `myproject` found in the `bin` directory, including shell scripts:

```bash
import setuptools
import glob

scripts = glob.glob('bin/myproject-*')
setuptools.setup(scripts=scripts)
```

Library code goes in the `src/myproject` directory. This can be split up into multiple modules. For example, you might have a `raw.py` module that contains functions to help with reading raw data and converting it to BIDS format, and a `task.py` module with functions to load and analyze behavioral data.

Python scripts can be placed in any of these modules. The [click](https://click.palletsprojects.com) package is really useful for setting up Python command line scripts. Take this script from the Sardonyx project for example:

```python
# sardonyx/src/sardonyx/raw.py
from pathlib import Path
import click

@click.command()
@click.argument("raw_dir", type=click.Path())
def garnet_rename_subjects(raw_dir):
    """Rename garnet participants."""
    raw_dir = Path(raw_dir)
    for old_path in raw_dir.iterdir():
        old_name = str(old_path.name)
        new_name = "_".join(old_name.split("_")[:2])
        new_path = old_path.parent / new_name
        old_path.rename(new_path)
```

This simple function takes in a directory and renames the subdirectories to remove subject initials. The `@click` statements at the top indicate that this function should also be callable as a command line script, and specify what arguments the user needs to specify.

To make this script work, we need to also specify in the `pyproject.toml` file that it should be installed as a script, by adding/editing a section called `[project.scripts]`:

```bash
[project.scripts]
garnet-rename-subjects = "sardonyx.raw:garnet_rename_subjects"
```

Now, we need to reinstall the package by running:

```bash
pip install -e .
```

When that runs, you should be able to see the script:

```bash
garnet-rename-subjects --help
```

That should print out information about how to call the script.

Once you've installed your package, scripts and notebooks can call functions defined in your modules, using the same syntax as for third-party packages. For example, the Sardonyx function `get_subjects` can be called by installing Sardonyx using pip, importing the module (e.g., `from sardonyx import task`), and then calling the function (e.g., `subjects = task.get_subjects("garnet")`). It's generally best to place function definitions in a module, rather than in a notebook or a standalone script, so that you can easily call the functions from anywhere by importing your module.
