# With pip:

Currently, we are building using [Setuptools](https://setuptools.pypa.io/en/latest/index.html) via a `pyproject.toml` file as specified in [PEP 518](https://peps.python.org/pep-0518/). This may allow us to switch out the build backend (or frontend) later.

For now, the package can be built by running
```
python -m build
```
from within the project directory. After that
```
pip install --editable .
```
will install the package in editable mode, which means that changes in the project directory will affect the code that is run (i.e., the installation will not copy over the code to `site-packages` but simply link the project directory. 

**Note:**
Due to [this pyzmq issue](https://github.com/zeromq/libzmq/issues/3313), if you're running on Ubuntu, you need to specify
```
pip install -e . --no-binary pyzmq
```

When uninstalling, be sure to do so _from outside the project directory_, since otherwise, `pip` only appears to find the command line script, not the full package.

# Optional dependencies
By default, the procedure above only installs the requirements for running _improv_ itself. If you also want to run tests and build documentation, you should run, e.g.,
```
pip install -e .[tests,docs]
```
(on bash) or
```
pip install -e ".[tests,docs]"
```
(on zsh for newer Macs).

# Building documents locally
Currently, we have [GitHub Actions](https://docs.github.com/en/actions) set up to build the Jupyter Book [automatically](https://jupyterbook.org/en/stable/publish/gh-pages.html#automatically-host-your-book-with-github-actions). But for previewing changes locally, you will want to build the documents and check them yourself.

To do that, you'll first need to install the docs dependencies with
```
pip install -e .[docs]
```
Then simply run
```
jupyter-book build docs
```
and open `docs/_build/html/index.html` in your browser.