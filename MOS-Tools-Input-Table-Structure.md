# MOS Widget
The table file should have the following structure. It’s important to understand that column names are currently defined *explicitly*; that is, the MOS tool requires these in order to find the corresponding information.

The first row of the table must contain the column names (preferably all lowercase) if you want the corresponding tools (i.e. if you don’t have the spectrum2d column, nothing will be shown in the MOS tool for that plot):

Column Name    | Description
-------------- | -----------
`id`           | ID of source
`ra`           | RA of center of the slit (not of the source) (format: either as a string, e.g. "17h58m32.58s", or in decimal degrees).  If using string formatting, the RA cannot contain spaces because the default ascii table reader uses space as a delimiter.
`dec`          | Dec of center of the slit (not of the source) (format: either as a string, e.g. "66d40m09.88s", or in decimal degrees).   If using string formatting, the Dec cannot contain spaces because the default ascii table reader uses space as a delimiter.
`spectrum1d`   | The *relative* path of the 1d spectrum files, including its name. E.g. if this table file exists at `/Users/nearl/my_mos_data/table.dat` and the 1d spectrum file is in `/Users/nearl/my_mos_data/my_1d_spectra/012345.1d.spectrum.fits`, then I would use `my_1d_spectra/012345.1d.spectrum.fits`.
`spectrum2d`   | The *relative* path of the 2d spectrum files (see above).
`cutout`       | The *relative* path of the cutout images (see above).
`slit_width`    | This is the spatial extent in the x-direction of the aperture overlay, centered on (`ra`, `dec`).
`slit_length`    | This is the spatial extent in the y-direction of the aperture overlay, centered on the (`ra`, `dec`).

Any other columns are not used by the MOS tool (but can be used by the table viewer, scatter plot, etc, and will be shown in the information panel), so feel free to add whatever else.

# Cutout Helper Tool
To pre-generate the cutouts requires a separate table with information on each region:

Column Name           | Description
--------------------- | -----------
`id`                  | The source id.
`ra`                  | The RA of the center of the slit. (format: 17h58m32.58s)
`dec`                 | The Dec of the center of the slit. (format: 66d40m09.88s)
`cutout_x_size`       | The size in `x` of the cutout, in angular units.
`cutout_y_size`       | The size in `y` of the cutout, in angular units.
`spatial_pixel_scale` | The pixel scale in angular units per pixel units.
`slit_pa`             | The slit position angle in angular units.

An example of using a table and the cutout helper tool can be seen [here](https://gist.github.com/larrybradley/0ab68feb1e0fd386b120).