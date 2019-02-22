**This should work, but there are many dependency issues that are difficult to follow in these fast moving changes**


In order to setup a conda environment to have `cubeviz`, `specviz` and `specutils` installed from the master branch follow the instructions below. This will be useful to test PR's merged the same day (don't need to wait for an overnight build).

## One Time Conda Environment Setup

Run the following commands the first time in order to setup the conda environment and to do the initial install of cubeviz, specviz and specutils from their master branches.

```
$ conda create -n cubeviz-master python=3.6 numpy matplotlib
$ source activate cubeviz-master
$ pip install --upgrade git+https://github.com/spacetelescope/cubeviz 
$ pip install --upgrade git+https://github.com/spacetelescope/specviz 
$ pip install --upgrade git+https://github.com/astropy/specutils 
```

Note: This may end up with a broken environment as specviz master, and cubeviz master may not be in-sync due to current development.

## Regular Upgrade To Conda Environment (Based on Master)

To upgrade your conda environment, created above, to remain current with `specviz` and `specutils` master, the following can be run:

```
$ source activate cubeviz-master
$ pip install --upgrade git+https://github.com/spacetelescope/cubeviz 
$ pip install --upgrade git+https://github.com/spacetelescope/specviz 
$ pip install --upgrade git+https://github.com/astropy/specutils 
```

Now you can run `cubeviz` and it will be based on GitHub master from `cubeviz`, `specviz` and `specutils`.

## Install CubeViz From a Branch (useful for testing PRs)

To install `cubeviz` from a branch that is not master from a user's fork one can do:
```
$ pip install --upgrade git+https://github.com/<github_user>/cubeviz@<branch_name>
```

for example to install the `fix-bug` branch from `nmearl`'s repo one can do:
```
$ pip install --upgrade git+https://github.com/nmearl/cubeviz@fix-bug
$ pip install --upgrade git+https://github.com/nmearl/specviz@fix-bug
```

To find the branch information go to the PR and look for the line that is like:
```
nmearl wants to merge 4 commits into spacetelescope:master from nmearl:fix-bug
```

It is the last part of this that is needed as that shows the github user and the branch name.

## Install CubeViz / Specviz For Integration Testing

Use the following two lines if you want to test the current Cubeviz/Specviz integration.

```
$ pip install --upgrade git+https://github.com/nmearl/cubeviz@master
$ pip install --upgrade git+https://github.com/nmearl/specviz@master
```

