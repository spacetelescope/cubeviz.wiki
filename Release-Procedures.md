This page outlines basic procedures for creating a new release. It is currently WIP.

Link to [creating a pgp key](http://docs.astropy.org/en/stable/development/releasing.html#key-signing-info) for signing tags and releases. More detail required.

### Releasing a new major version

For the purposes of this tutorial, we will assume that we are releasing version `1.0.0`. We will also assume that there already exists a `stable` branch that represents the most recently released version prior to this one (e.g. `0.2.1`, or something like that).

1. From tip of `master`, create a new branch for the 1.0 release series:

`$ git checkout -b 1.0.x master`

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

### Other important things
* Update `conda-forge` and `astroconda` recipes