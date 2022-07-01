1. Make sure everything you want in the release is merged into the master branch and both the test and wheel build workflows succeeded
2. Bump the version number in `ndsplines/version.py` to the new version to release, `X.Y.Z`
3. Commit the change and push<sup>[1]</sup>
4. Go to [Releases](https://github.com/kb-press/ndsplines/releases) and create a new release with a new tag `vX.Y.Z` and title `ndsplines vX.Y.Z`
5. Wait for [GitHub Actions](https://github.com/kb-press/ndsplines/actions) to run the wheel build workflow for the tag event (takes ~15 minutes)
6. Check [PyPI](https://pypi.org/project/ndsplines/) to make sure the deployment worked<sup>[2]</sup>
7. (Optional) Install/upgrade to the latest version from PyPI locally and run an example or two

----

<sup>[1]</sup>Or do it through a pull request if there are *any* other changes. Perhaps it'd be nice at some point to have a release workflow that involves [updating a changelog](https://keepachangelog.com/en/1.0.0/).

<sup>[2]</sup>See [these instructions](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/) for how this was set up). If this happens to fail for some reason, you can download the artifact from the tag Actions run and upload them manually with `twine`.