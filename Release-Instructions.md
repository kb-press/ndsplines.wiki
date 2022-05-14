1. Make sure everything you want in the release is merged into the master branch
2. Create a new branch (e.g. `release-X.Y.Z`)
3. Bump the version number in `ndsplines/version.py` to the new version to release
4. Commit the change and create a pull request
5. Check [GitHub Actions](https://github.com/kb-press/ndsplines/actions) to make sure the workflow finished successfully
6. Merge the pull request
7. Go to [Releases](https://github.com/kb-press/ndsplines/releases) and create a new release with a new tag `vX.Y.Z` and title `ndsplines vX.Y.Z`
8. Wait for Actions to run again and check [PyPI](https://pypi.org/project/ndsplines/) to make sure the deployment worked (see [these instructions](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/) for how this was set up). If this happens to fail for some reason, you can download the artifact from the tag Actions run and upload them manually with `twine`.