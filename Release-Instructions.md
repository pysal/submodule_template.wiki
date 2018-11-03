# Instructions for releasing a PySAL package

PySAL packages use a standard release process that involves two targets:

- github release
- pypi release

Following these two releases, updates for the PySAL.org site should be made to pubicize the releaes.

## Github release

1. Enusre all tests are passing
2. On GitHUB, go to the main page of the repository
3. Under the repository name, click **Releases**
4. Click **Draft a new release**
5. On your clone, use `tools/gitcount.ipynb` to generate the main content of your release notes
6. Use that content also to update the `CHANGELOG.md` that is part of your source.
6. Commit your updated `CHANGELOG.md` and issue a PR to upstream.
6. After your PR is merged, Click **Publish release** on GitHUB.
7. Move on to do the pypi release

## PyPi release

1. If you have not done so already, register your package on [pypi](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/quickstart.html#register-your-package-with-the-python-package-index-pypi).
1. Based on the github release you just completed, download the tarball associated with that release
2.  Unpack the tarball, and `cd` into the source directory
3. `python setup.py sdist upload`
4. Move on to announce your release to the community.

## News

1. See the instructions for updating [pysal.org](https://github.com/pysal/pysal.github.io/wiki/Setting-up-&-editing-pysal.github.io)