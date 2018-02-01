These steps allow developers to test conda recipes locally, before they are made available in public conda channels. The ultimate goal behind this is to allow testers to use `astroconda-dev` as a rolling release channel for test updates.

1. Install `conda-build`:

`$ conda install conda-build`

2. Check out the `astroconda-dev` recipe repository:

`$ git clone git@github.com:astroconda/astroconda-dev`
OR
`$ git clone https://github.com/astroconda/astroconda-dev`

3. Make any modifications to the recipes that are necessary before testing.
4. Build the recipes necessary for CubeViz:
```
$ conda build radio-beam
$ conda build spectral-cube
$ conda build specviz
$ conda build cubeviz
```

5. Create a new environment for testing and activate it
```
$ conda create -n test-cubeviz-conda python=3.6
$ source activate test-cubeviz-conda
```

6. Install development version of `glue`

`$ conda install -c glueviz/label/dev -c glueviz glue-core`

7. Install local build of `cubeviz`:

`$ conda install --use-local cubeviz`

8. Run and/or test `cubeviz`