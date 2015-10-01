The table file should have the following structure. It’s important to understand that column names are currently defined *explicitly*; that is, the MOS tool requires these in order to find the corresponding information.

The first row of the table must contain the column names (preferably all lowercase) if you want the corresponding tools (i.e. if you don’t have the spectrum2d column, nothing will be shown in the MOS tool for that plot):

Column Name    | Description
-------------- | -----------
`id`           | ID of source
`ra`           | RA of source
`dec`          | Dec of source
`spectrum1d`   | The *relative* path of the 1d spectrum files, including its name. E.g. if this table file exists at `/Users/nearl/my_mos_data/table.dat` and the 1d spectrum file is in `/Users/nearl/my_mos_data/my_1d_spectra/012345.1d.spectrum.fits`, then I would use `my_1d_spectra/012345.1d.spectrum.fits`.
`spectrum2d`   | The *relative* path of the 2d spectrum files (see above).
`cutout`       | The *relative* path of the cutout images (see above).
`overlay_pos`  | The center point of the aperture, in units of `cutout`.
`overlay_x`    | This is the spatial extent in the x-direction of the aperture overlay, centered on `overlay_pos`.
`overlay_y`    | This is the spatial extent in the y-direction of the aperture overlay, centered on the `overlay_pos`.

Any other columns are not used by the MOS tool (but can be used by the table viewer, scatter plot, etc, and will be shown in the information panel), so feel free to add whatever else.


Nick
