These are the rough steps for publishing a new version of Spectrum.

0. Make sure all changes you want are merged into the `master` branch.
1. Create a new branch off master for the version bump, e.g. `release-x.y.z`
2. Update the version numbers and any documentation in `README.md` and anywhere else necessary.
3. Create a pull request from the branch. This runs a build on Travis CI.
4. When everything looks good and runs green, create an **annotated** tag in Git to mark the official version. `git tag -a x.y.z -m "Release version x.y.z"` (tags should just be semver numbers, no `v` prefix or anything.)
5. Push the tag to GitHub. This triggers another Travis CI build, which will publish the release artifacts. Publishing only happens on annotated tag builds.
6. Merge the pull request
7. Update the [release notes on GitHub](https://github.com/greghaskins/spectrum/releases) to provide some info about what is new/changed/fixed in this new version.