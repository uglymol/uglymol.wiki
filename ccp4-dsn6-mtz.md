## Electron density file formats: CCP4, DSN6 or MTZ?

trade-offs to consider when picking the format for web app

### mtz
(the same applies to other reflection files)

Probably the best choice - almost all crystallographic programs nowadays can calculate electron density on the fly. But as of today (2016-07-05) no web apps can handle it, so we are yet to see what will be the performance of map calculation in the browser (but probably good enough).

### DSN6 / O maps
Old and rarely used today, but O maps are still available from the Electron Density Server.
Nat Echols implemented it in xtal.js (and thus it landed in UglyMol) because it's small - only 1 byte per grid point.
The format defines how the bytes are scaled to get the real values.

### CCP4/MRC map - mode 2
The most popular map format. Grid points are set as 4-byte floats, so the map size can be 4 times larger than DSN6. But the format may include *symmetry records*, so the map for the whole unit cell may be written as 1/Nth of the grid points in the cell and N symmetry records.
That's how it is written when you open MTZ file in Coot and do File > Export Map.

### CCP4/MRC map - mode 0

Like mode 2, but grid values are given as bytes - signed chars. In MX such maps are widely used only for 0/1 masks.
While this format has been supported by Clipper and therefore by Coot and CCP4MG for years, no-one was using it and, [until recently](https://github.com/pemsley/coot/issues/15), Clipper was reading the data as unsigned values.

If downloading normal (mode 2) CCP4 map is too slow, you may convert them to mode 0 using
[mapmode2to0](https://github.com/uglymol/uglymol/blob/master/tools/mapmode2to0)
(we're still testing it)

### CCP4/MRC map - other modes

Not used in macromolecular crystallography, but other communities have interested in it, as discussed in [a paper about MRC2014 extensions](http://dx.doi.org/10.1016/j.jsb.2015.04.002).
I haven't seen any JavaScript implementation handling modes other than 2 and 0.


## Size comparison

TODO: take a few PDBs and make a table of files sizes of MTZ, CCP4 and DSN6 files.

|PDBID | SF CIF | normal MTZ | small MTZ | CCP4 (EDS) | CCP4 M2 | CCP4 M0 | O map (EDS) |
|------|--------|------------|-----------|------------|---------|---------|-------------|
|1mru  |        |            |           |            |         |         |             |