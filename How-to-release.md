This is a guide on how to publish and ship a new release of the windpowerlib.

### Before release
1. Check `setup.py`
    1. Version correct?
    2. Version of depending packages: Are lower and upper limits correct? Are new versions included?
2. Update version number in [`__init__` file](https://github.com/wind-python/windpowerlib/blob/dev/windpowerlib/__init__.py) 
2. Make sure desired changes (PRs) are merged to `dev`
2. Check docs
    1. Build docs locally

       `sphinx-build -b html path/to/doc/ output/path/`
    2. Remove errors and warnings as far as possible
3. What's new
    1. Set release date in "What's new"
    2. Make sure list of changes, bug fixes and new features is complete. Consider to scan issues attached to the milestone that were closed.

### Actual release process
1. Merge `dev` to `master`
3. Create a [release tag](https://github.com/openego/edisgo/releases) on `master`. Preferably, use GitHub for that.
4. Pull master to your local repository (incl. new tag)
5. Release via [PyPI](https://pypi.python.org/pypi/edisgo) (if you don't have permissions for this repo, ask someone who does)
   1. The upload requires a `~/.pypirc` file with your PyPI credentials.
   2. Make sure you are in `master` branch.
   3. Use `python3 setup.py register sdist upload` to register and upload package to PyPI.


### After the release
1. Set version for next release in setup.py of `dev`
2. Create "What's new" file for next version
2. Celebrate! :fireworks: :champagne: :clap: