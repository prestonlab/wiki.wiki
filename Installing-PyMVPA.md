The [PyMVPA](http://www.pymvpa.org/index.html) package was originally written for Python 2, and has been unsupported for some time. There is, however, an unofficial version of [PyMVPA](https://github.com/mortonne/PyMVPA) by Neal Morton that has been partially updated to avoid some problems that have cropped up since then. It's not as well-tested as PyMVPA was when it was supported, but it may work for your purposes (e.g., pattern classification, running searchlight analysis).

To install on TACC (tested on Frontera), first create a virtual environment for your project if you haven't already:

```bash
module load python3
python3 -m venv my_env_dir
. my_env_dir/bin/activate
pip install -U pip
```

When you activate the environment, the command prompt should change to show the environment name in parentheses. Once you have activated a Python 3 environment, install PyMVPA dependencies:

```bash
pip install numpy scipy nibabel scikit-learn
```

Finally, install PyMVPA:

```bash
mkdir -p ~/analysis
cd ~/analysis
git clone https://github.com/mortonne/PyMVPA.git
cd PyMVPA
module load swig # only necessary for building/installation
python setup.py build_ext
python setup.py install
```

You may see some warnings when running the build step. The installation generally seems to work though.

A basic check that the install worked is to make sure you can import the package without errors:

```bash
python -c 'import mvpa2'
```

Finally, you may want to install pprocess. This package is used to run searchlights on multiple cores.

```bash
pip install git+https://github.com/mortonne/pprocess.git
```
