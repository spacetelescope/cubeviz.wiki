This page outlines basic procedures for creating a new release. It is currently WIP.

Link to [creating a pgp key](http://docs.astropy.org/en/stable/development/releasing.html#key-signing-info) for signing tags and releases. More detail required.

## Releasing a new major or minor version

For the purposes of this tutorial, we will assume that we are releasing version `1.0.0`. We will also assume that there already exists a `stable` branch that represents the most recently released version prior to this one (e.g. `0.2.1`, or something like that). These instructions apply to both major and minor version releases.

### Preparing the release branches

1. From tip of `master`, create a new branch for the 1.0 release series:

`$ git checkout -b 1.0.x master`

If we were packaging a minor version release, say 1.2 for example, we would create a `1.2.x` branch instead.

2. Tag the release candidate:

`$ git tag -s 1.0.0rc -m "Tagging v1.0.0 release candidate"`

3. Push the new `1.0.x` branch to `spacetelescope/cubeviz` and also the `1.0.0rc` tag (this step will depend on the way your remotes are named):

`$ git push stsci 1.0.x 1.0.0rc`

4. Create a PR from `1.0.x` into `stable`. Wait for CI to complete Do **NOT** delete the `1.0.x` branch once the PR is merged. It will be useful later.

5. Once CI passes, merge the PR and update your local version of the `stable` branch:

`$ git remote update`
`$ git checkout stable`
`$ git pull`

6. Update the version in `setup.py` to reflect the release version of `1.0.0`, and commit the change:

`$ git commit -a -m "Update version to 1.0.0 in setup.py"`

7. Update the release date corresponding to version 1.0.0 in the change log, and commit the change:

`$ git commit -a -m "Update change log to reflect v1.0.0 release"`

### Creating the package

1. Create a clean environment for preparing the release. We do this to make sure that our build script does not have any dependencies that we are not aware of:

`$ conda create -n cubeviz-release-1.0.0 python=3.6`
`$ source activate cubeviz-release-1.0.0`

2. Make sure that `twine` is installed in your environment:

`$ pip install twine`

3. Clean the source tree of all existing build artifacts. The easiest way to do this is using `git clean -dfx`, but you will need to **BE CAREFUL**. This command will remove all uncommitted files from your working tree, so make sure to move anything that you want to keep (or commit it to another branch):

`$ git clean -dfx`

4. From the top level of the source tree, use `setuptools` to build a source distribution:

`$ python ./setup.py build sdist`

### Testing the package

There should now be a new directory in your source tree called `dist` that contains a package called `cubeviz-1.0.0.tar.gz`.

1. Create a clean environment for testing the package (it's probably safe to use the same environment we created for building the package, but you can create a new environment out of an abundance of caution):

`$ conda create -n cubeviz-release-test python=3.6`
`$ source activate cubeviz-release-test`

2. Use `pip` to install the package that you just created:

`$ pip install /path/to/cubeviz/dist/cubeviz-1.0.0.tar.gz`

If installing the package fails, you will need to fix the problems and rebuild the package. See [this section](addressing-bugs-while-packaging) for more information.

3. If the package installs successfully, then run `cubeviz` and perform any tests that will increase confidence in the release. If any bugs are discovered at this point, see [this section](addressing-bugs-while-packaging) for more information. **IMPORTANT**: When performing this step, do **NOT** run `cubeviz` from the source directory. Instead, move to some other directory far away from your `cubeviz` source tree. We want to make sure that the package was properly installed in your environment, and that you are testing the installed version.

### Releasing the package

Now that the package has been tested, and any bugs have been resolved, it is time to release the package.

1. Tag the commit on `stable` corresponding to the actual release:

`$ git tag -s 1.0.0 -m "Tagging v1.0.0 release"`

2. Create a pgp signature for the package:

`$ gpg --detach-sign -a dist/cubeviz-1.0.0.tar.gz`

This will create a pgp signature file at `dist/cubeviz-1.0.0.tar.gz.asc`.

3. Upload the package and signature to PyPi using `twine`:

`$ twine upload dist/cubeviz-1.0.0.tar.gz*`

You will be prompted for a PyPi username and password, so you will need to have an account before executing this step. If you already have an account, you will need be added as either an owner or maintainer to the `cubeviz` package. **NOTE**: If you intend to upload the pgp signature, it must be done during the same `twine` upload as the package itself. It is **NOT** possible to add a pgp signature to a package that has already been published to PyPi.

### Final steps

Hooray, your package is published! That wasn't too terrifying, right? Now there are just a few things to do to get your source repository in working order for the next release.

1. Publish the tag you created for the 1.0.0 release:

`$ git push stsci 1.0.0`

2. Bump the version in `setup.py to an unreleased version (`1.0.1dev` in the case of this example) and commit.

3. Add a section to the change log for the unreleased version and commit.

4. Push these changes to `stsci/stable` (remote name may vary depending on local setup).

4. Since the last two commits were on stable, `git cherry-pick` these commits back onto master, and push them to `stsci/master` (again, remote name may vary).

### Addressing bugs while packaging

## Preparing a bugfix release

### Releasing for conda

Once the package has been released to PyPi, it is time to update the relevant conda recipes. At the very least this will include `astroconda`, but it may also include `conda-forge`.