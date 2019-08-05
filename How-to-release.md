This is a guide on how to publish and ship a new release of the windpowerlib.

### Before release
1. Check `setup.py`
    1. Version correct?
    2. Version of depending packages: Are lower and upper limits correct? Are new versions included?
       COMMENT: put upper limit of next version that could have an API break (example: pandas newest version: 0.23.1 --> put 0.24.0 as upper limit
2. Update version number in [`__init__` file](https://github.com/wind-python/windpowerlib/blob/dev/windpowerlib/__init__.py) 
2. Make sure desired changes (PRs) are merged to `dev`
2. Check docs
    1. Build docs locally
       `sphinx-build -b html path/to/doc/ output/path/`
    2. Remove errors and warnings as far as possible
3. What's new
    1. Set release date in "What's new"
    2. Make sure list of changes, bug fixes and new features is complete. Consider to scan issues attached to the milestone that were closed.
4. README
    1. Last check on README file because it will be the first page on PyPi
    2. Check the rendering of the README file.
        1. `pip install readme_renderer`
        2. `python setup.py check -r -s`
        3. If errors occur fix them now and check again (b). It is NOT possible to fix them after the release.

### Actual release process
1. Merge `dev` to `master`
2. Check the rendering of the README file  on the master `python setup.py check -r -s`
3. Create a [release tag](https://github.com/wind-python/windpowerlib/releases) on `master`. 
4. Pull master to your local repository and check if the new tag is there. (If you do not see the tag type 'git fetch'.)
5. Release via [PyPI](https://pypi.python.org) (this [link](https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives) may be helpful).
   1. Make sure you are in `master` branch and the latest commit.
   2. Make sure you have the latest versions of setuptools and wheel installed:

      `python3 -m pip install --user --upgrade setuptools wheel`

   3. Now run this command from the same directory where setup.py is located:

      `python3 setup.py sdist bdist_wheel`

   4. Run Twine to upload all of the archives under dist to TestPyPI (you need to [register at TestPyPI](https://test.pypi.org/account/register/) first)

      `(python3 -m) twine upload --repository-url https://test.pypi.org/legacy/ dist/*`

   5. Before uploading to PyPI you can now test the uploaded package by installing it from TestPyPI and check if everything works correctly.

      `python3 -m pip install --index-url https://test.pypi.org/simple/ --no-deps example-pkg-your-username`

   6. If everything works as expected you can now upload the new windpowerlib version to PyPI.

      `twine upload dist/*`

6. Adapt the zenodo entry according to [#6](https://github.com/wind-python/windpowerlib/issues/6) and add the actual badge to the README file.


### After the release
1. Set version for next release in setup.py and [`__init__` file](https://github.com/wind-python/windpowerlib/blob/dev/windpowerlib/__init__.py) of `dev`
2. Create "What's new" file for next version
2. Celebrate! :fireworks: :champagne: :clap: