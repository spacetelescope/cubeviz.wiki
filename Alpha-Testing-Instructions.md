These instructions are for alpha testers of cubeviz to ensure that they have the latest development version of cubeviz and all of its dependencies.

We will first create a Python environment where we will install Cubeviz and its dependencies. The Python environment is created using a package called Miniconda. So, first you will install Miniconda. Next you will download and run a script that creates a new, isolated Miniconda environment with the development version of Cubeviz and all of its dependencies. You can then activate this environment and run Cubeviz!

# Install Miniconda
Follow the [installation instructions](https://conda.io/miniconda.html) found on the Miniconda website. When asked whether miniconda should be appended to your system PATH, make sure to select yes.

Note that we have encountered issues with older versions of miniconda, so if you already have it installed, it might be a good idea to update.


# 0.2.0rc1
* Everything up to this point
* Stats on slice and regions

*To update to this version*

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-rc1.sh https://gist.githubusercontent.com/brechmos-stsci/604cc2a5a5fb679e9facaaa1450a5663/raw/02c0a1d36d44a4256d9aa38273885d2b8f65ec99/cubeviz-rc1.sh

```

-- or --

```
$ curl -o cubeviz-rc1.sh https://gist.githubusercontent.com/brechmos-stsci/604cc2a5a5fb679e9facaaa1450a5663/raw/02c0a1d36d44a4256d9aa38273885d2b8f65ec99/cubeviz-rc1.sh

```

2. Run the script:
```
$ sh cubeviz-rc1.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate cubeviz-rc1
```

4. Run cubeviz
```
$ cubeviz
```

# 0.1.dev914
* Added description to specviz spectral smoothing [#365](https://github.com/spacetelescope/cubeviz/pull/365)
* Viewer UI minor changes [#369](https://github.com/spacetelescope/cubeviz/pull/369)
* Fix for loading data from three separate files [#377](https://github.com/spacetelescope/cubeviz/pull/377)
* Prevent multiple moment maps created that are exactly the same [#366](https://github.com/spacetelescope/cubeviz/pull/366)
* Scrub cubes as they load so most will now load [#374](https://github.com/spacetelescope/cubeviz/pull/374)
* Collapse cube reworked [#368](https://github.com/spacetelescope/cubeviz/pull/368)

*To update to this version*

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-dev914.sh https://gist.githubusercontent.com/brechmos-stsci/dd96962921018f0abbf15063e3e5b391/raw/f41a8c31a1eac6f8fdf3da7cbfa62760a45bf164/cubeviz-dev914.sh
```

-- or --

```
$ curl -o cubeviz-dev914.sh https://gist.githubusercontent.com/brechmos-stsci/dd96962921018f0abbf15063e3e5b391/raw/f41a8c31a1eac6f8fdf3da7cbfa62760a45bf164/cubeviz-dev914.sh
```

2. Run the script:
```
$ sh cubeviz-dev914.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate test-cubeviz-conda
```

4. Run cubeviz
```
$ cubeviz
```

# 0.1.dev809
* Major backend re-working + fix for units passing to specviz [#343](https://github.com/spacetelescope/cubeviz/pull/343)
* Flux unit change-ability [#339](https://github.com/spacetelescope/cubeviz/pull/339)
* Export GUI re-worked [glue/#1636](https://github.com/glue-viz/glue/pull/1636)
* Glue arithmetic GUI re-worked [glue/#1637](https://github.com/glue-viz/glue/pull/1637)
* Fix specviz broken spectral smoothing [specviz/#384](https://github.com/spacetelescope/specviz/pull/384)
* Add median stats for regions [#362](https://github.com/spacetelescope/cubeviz/pull/362)
* Also includes some smaller fixes.

*To update to this version*

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-dev809.sh https://gist.githubusercontent.com/brechmos-stsci/750b178f2bfb6274654a3164999d02bf/raw/9ca1c76ff470d1176ea1cdbbefae330230feb48f/cubeviz-dev809.sh
```

-- or --

```
$ curl -o cubeviz-dev809.sh https://gist.githubusercontent.com/brechmos-stsci/750b178f2bfb6274654a3164999d02bf/raw/9ca1c76ff470d1176ea1cdbbefae330230feb48f/cubeviz-dev809.sh
```

2. Run the script:
```
$ sh cubeviz-dev809.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate test-cubeviz-conda
```

4. Run cubeviz
```
$ cubeviz
```


# 0.1.dev708
* Thicker lines in specviz [specviz/#373](https://github.com/spacetelescope/specviz/pull/373)
* 2D components auto show in 1st viewer (not active viewer) [#322](https://github.com/spacetelescope/cubeviz/pull/322)
* Fitting of spectral components [specviz/#375](https://github.com/spacetelescope/specviz/pull/375)
* Better error message if input fits file not found [#332](https://github.com/spacetelescope/cubeviz/pull/332)
* New cubeviz logo [#333](https://github.com/spacetelescope/cubeviz/pull/333)
* Redshift from cubeviz [#331](https://github.com/spacetelescope/cubeviz/pull/331)
* Hover flux values [#335](https://github.com/spacetelescope/cubeviz/pull/335)
* Cube smoothing units information [#336](https://github.com/spacetelescope/cubeviz/pull/336)

*To update to this version*

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-dev708.sh https://gist.githubusercontent.com/brechmos-stsci/bf44ae998b278aaa79c9e9e1726b8b0d/raw/8fd6937931eae30764e6ef4ea3e6241741ca581b/cubeviz-dev708.sh
```

-- or --

```
$ curl -o cubeviz-dev708.sh https://gist.githubusercontent.com/brechmos-stsci/bf44ae998b278aaa79c9e9e1726b8b0d/raw/8fd6937931eae30764e6ef4ea3e6241741ca581b/cubeviz-dev708.sh
```

2. Run the script:
```
$ sh cubeviz-dev708.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate test-cubeviz-conda
```

4. Run cubeviz
```
$ cubeviz
```

# 0.1.dev641

* 2D derived images (collapse cube and moments) will display in the active viewer and not, by default, as an overlay, though overlay is still selectable) [#317](https://github.com/spacetelescope/cubeviz/pull/317)
* Display mean and standard deviation of regions [#316](https://github.com/spacetelescope/cubeviz/pull/316)
* Ability to load SINFONI, and CWI cubes (see [IFU Loader docs](https://confluence.stsci.edu/display/~crjones/Cubeviz+Data+Files)) [#279](https://github.com/spacetelescope/cubeviz/pull/279)
* Hide the median spectrum in specviz if one or more spatial regions are defined [specviz/#372](https://github.com/spacetelescope/specviz/pull/372)
* Removed old method of updating [#315](https://github.com/spacetelescope/cubeviz/pull/315)

*To update to this version*

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-dev641.sh https://gist.githubusercontent.com/brechmos-stsci/e7fb8389e4bc9e53479425895195aa0c/raw/d0efed865bc4d380069493201199d4d8f817fd54/cubeviz-dev641.sh
```

-- or --

```
$ curl -o cubeviz-dev641.sh https://gist.githubusercontent.com/brechmos-stsci/e7fb8389e4bc9e53479425895195aa0c/raw/d0efed865bc4d380069493201199d4d8f817fd54/cubeviz-dev641.sh
```

2. Run the script:
```
$ sh cubeviz-dev641.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate test-cubeviz-conda
```

4. Run cubeviz
```
$ cubeviz
```

# 0.1.dev609

* Sexagesimal Coordinates as default and ability to change them
* "Other" Contour rather than "Custom" Contour
* Left side bar show by default
* New ROI by default
* Some other small fixes

*To update to this version*

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-dev609.sh https://gist.githubusercontent.com/brechmos-stsci/cc407f7cbaddd3ce5a49aef89af689d3/raw/8f2753bc0c98b8cb07c84b7223e541bd81a9ad98/cubeviz-dev609.sh
```

-- or --

```
$ curl -o cubeviz-dev609.sh https://gist.githubusercontent.com/brechmos-stsci/cc407f7cbaddd3ce5a49aef89af689d3/raw/8f2753bc0c98b8cb07c84b7223e541bd81a9ad98/cubeviz-dev609.sh
```

2. Run the script:
```
$ sh cubeviz-dev609.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate test-cubeviz-conda
```

4. Run cubeviz
```
$ cubeviz
```