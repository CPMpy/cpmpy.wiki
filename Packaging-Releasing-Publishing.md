# If you have done this before (if not, read lower first)

- `python3 -m pytest tests` -- preferably on a pinac where you install as many solvers as possible in a fresh environment first
- preferably: do a fuzz run (https://github.com/CPMpy/fuzz-test), on re-generated test cases (`model_generator.py`)
- edit `changelog.md` (summarize all changes) and `cpmpy/__init__.py` (update version number, can otherwise mess up release to Pip) (**wait for next step to commit**)
- `git commit -am "release X.Y.Z"
- `git push`
- optional: `python3 -m build` (test if nothing will fail during build process, see below installation requirements for building) 
- `gh release create vX.Y.Z -F changelog.md`

Afterwards you might have to edit the release notes in the GitHub web UI. Apparently the GitHub cli can't distinguish version numbers in the `changelog.md`, and will thus include the entire file as the notes for the new release (instead of just the latest subsection).

After publishing the release, a GitHub workflow will automatically publish the new version to Pip.

Next, the documentation on "readthedocs" should be updated. Ask Tias for login credentials, go to the "stable" build and select "Rebuild version". Do the same for the "latest" build.


# Hotfix release

Follow these instructions if you want to make an out-of-master hotfix release. There are small differences which are easy to mess up, causing you to accidentally release the wrong target.

1) Create a branch starting from the last release (from the previous release tag).
2) Make hotfix changes, most likely cherry picking from master.
3) Run tests and fuzzing just like a regular release.
4) Edit `changelog.md` and `cpmpy/__init__.py` (just like a regular release)
5) `git commit -am "release X.Y.Z"
6) `git push`
7) Prepare the out-of-master release tag
    Make sure that you're in the branch to release
    - `git tag v_._._`
    - `git push origin v_._._`
8) `gh release create v_._._ -F changelog.md --verify-tag`

The `--verify-tag` is a safety check to see if you're releasing the correct target.

If by any chance you accidentally followed the regular release instructions when making a hotfix and have now accidentally released master, do the following:

> Note: this recovery only works if the release has not been pushed to pypi. Normally accidentally releasing master will fail the GitHub action due to duplicate CPMpy versions (since master will still have the old version in its `__init__.py`. Do check that this is the case before continuing.

1) Delete the GitHub release

    `gh release delete v_._._ --yes`

2) Delete the wrong remote tag

    `git push origin :refs/tags/v_._._`

3) Delete local tag if present

    `git tag -d v_._._`

Now try again.


---

Documentation related to packaging and pushing new versions to PYPI (pip). 
You will find information on how to make and configure `setup.py` in the references.

# Requirements
You can either use `PyPA build` or `setuptools`
- For PyPA build: `python3 -m pip install --upgrade build` this will relay on hot-installation of wheels.
- For setuptools: `python3 -m pip install --upgrade wheel`
- For both, install twine: `python3 -m pip install --upgrade twine`

# Building
**_Very Important:_ Make sure to update the __version__ field in `cpmpy/__init__.py` before building and releasing a new distribution. Also remember to push this commit before releasing**. 

As said, there are two ways to build, based on the existing packages at build time:
## PyPA build
---
After installing PyPa build, run this command 
- `python3 -m build` 

This command should output a lot of text and once completed should generate two files in the dist directory: 
```
dist/
  cpmpy-X.X.X-py3-none-any.whl
  cpmpy-X.X.X.tar.gz
```
The tar.gz file is a Source Archive whereas the .whl file is a Built Distribution. Newer pip versions preferentially install built distributions, but will fall back to source archives if needed. You should always upload a source archive and provide built archives for the platforms your project is compatible with.

---
## Setuptools
---
After installing PyPa build, run the following commands
-  To build the Source Archive `python3 setup.py sdist` 
-  To build the Built Distribution `python3 setup.py bdist_wheel`

The results of these commands is similar to PyPA with two files in the dist folders

---
## Documentation generation with sphinx
---
If you are doing documentation updates, you might want to check them first on your computer.

-  Make sure you have 'sphinx' and 'python3-sphinx-automodapi' installed on your system, as well as the python package `m2r2`
-  go into the 'doc/' directory
-  run 'make html', and it will generate html in '_build/html'

---
# Releasing & Publishing the distribution to PyPI (pip)

## Only first time (Already done: Ask Ahmed or Tias for the credentials)
--- 
The first thing you’ll need to do is register an account on [Test-PyPI](https://test.pypi.org/account/register/) or [PyPI](https://pypi.org/account/register/). Then create a PyPI API token so you will be able to securely upload the project (this should happen only one time, the first time we upload to PyPI). Don’t close the page until you have copied and saved the token — you won’t see that token again.

# Release
For releaseing there are two approaches, automatic using CLI and manual

## Automatic
---
You need to have the [github-cli](https://cli.github.com/) installed in your computer. 
- First create a file e.g changelog.md and add the release detials in there (i.e. main points of what has been changed from last release)
- Then simply run the following command to create and push a new release (e.g. example is version 0.5.5):  
  `gh release create v0.5.5 -F changelog.md`
## Manual (using the github interface)
---
Please follow the steps in this [procedure](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository#creating-a-release) to create a new release using the github web-interface.

# Publishing to PyPI (pip)
For publishing, the best practice is to release first so that the pipeline of publishing the package can automatically push the new distribution to PyPi.

---

## Automatically 
- First make a release of the last commit from the master branch.
- Publish that release, on publishing the release a workflow will execute to publish the code as well.

## Manually
---
Note To avoid having to copy and paste the token every time you upload, you can create a $HOME/.pypirc file and add the recieved credentials there:
```
[distutils]
	index-servers =
	    pypi
	    testpypi
[pypi]
	repository = https://upload.pypi.org/legacy/
  username = __token__
  password = <the token value, including the `pypi-` prefix>
[testpypi]
	repository: https://test.pypi.org/legacy/
  username = __token__
  password = <the token value, including the `pypi-` prefix>
```

To upload the package, use the following commands:
- For Test-PyPI use `twine upload --repository testpypi dist/*`
- For normal PyPI use `twine upload --repository pypi dist/*` or just `twine upload dist/*`

**After uploading the PyPi package, you need still need to release to github, please follow the release documentations**

---
# References
- Main python distribution documentation: [distributing-packages-using-setuptools](https://packaging.python.org/guides/distributing-packages-using-setuptools).
- A quick tutorial to deploy on: [Packaging Python Projects](https://packaging.python.org/tutorials/packaging-projects/)
- The .pypirc file [documentation](https://packaging.python.org/specifications/pypirc/)