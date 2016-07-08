## Electron density file formats: CCP4, DSN6 or MTZ?

trade-offs to consider when picking the format for web app

### mtz
(the same applies to other reflection files)

Probably the best choice - almost all crystallographic programs nowadays can calculate electron density on the fly.
But as of today (2016-07-05) no web apps can handle it, so we are yet to see what will be the performance of map calculation in the browser (but probably good enough).

### DSN6 / O maps
Old and rarely used today, but O maps are still available from the Electron Density Server.
Nat Echols implemented it in xtal.js (and thus it landed in UglyMol) because it's small - only 1 byte per grid point.
The format defines how the bytes are scaled to get the real values.

### CCP4/MRC map - mode 2
The most popular map format. Grid points are set as 4-byte floats, so the map size can be 4 times larger than DSN6.

But the format may include *symmetry records*, so the map for the whole unit cell may be written as 1/Nth of the grid points in the cell and N symmetry records.
That's how it is written when you open MTZ file in Coot and do File > Export Map.
It's less portable, though, because many programs ignore the symmetry transformations.

### CCP4/MRC map - mode 0
Like mode 2, but grid values are given as bytes - signed chars. In MX such maps are widely used only for 0/1 masks.
While this format has been supported by Clipper and therefore by Coot and CCP4MG for years,
no-one was using it and, [until recently](https://github.com/pemsley/coot/issues/15), Clipper was reading the data as unsigned values.

If downloading normal (mode 2) CCP4 map is too slow, you may convert them to mode 0 using
[mapmode2to0](https://github.com/uglymol/uglymol/blob/master/tools/mapmode2to0)
(we're still testing it)

### CCP4/MRC map - other modes
Not used in macromolecular crystallography, but other communities have interested in it,
as discussed in [a paper about MRC2014 extensions](http://dx.doi.org/10.1016/j.jsb.2015.04.002).
I haven't seen any JavaScript implementation handling modes other than 2 and 0.


## Size comparison

I didn't want to overdo it, so I picked only a few examples, without any key. I used:
* MTZ, CCP4 and DSN6 maps from [EDS](http://eds.bmc.uu.se/eds/),
* Coot and mapmode2to0 to convert the MTZ file to CCP4 files with symmetry operations, as as described above,
* CCP4 *cad* to make the MTZ file smaller - leaving only h,k,l and 4 columns used for maps.
* and gzip (without any flags) to check the compressed sizes.

Notes:

* Two map files (normal and diff) are needed in place of a single MTZ file.
* The size of MTZ depends on the columns included.
  MTZ files from EDS have 14 columns, from PDB\_REDO - 13 columns.
* EDS (DATAMAN?) and [PDBj](http://pdbj.org/edmapViewer_molmil?pdbid=4ZHD)
  generate CCP4 maps around the molecule,
  clipper/coot - for (the smallest?) part of the grid
  that can be expanded by symmetry records.
* Grid spacing (sampling interval) depends somewhat on the program used to generate the map.

SF CIF files (from PDB) are shown just for comparison.
Sizes are in kB.

|PDBID|space group|num. refl.| SF CIF |  MTZ   |small MTZ|CCP4 (EDS)|CCP4 (coot)|CCP4 (m.0)| DSN6|
|-----|-----------|----------|--------|--------|---------|----------|-----------|----------|-----|
|1MRU | P12₁1     |  14335   |  564   |   788  |         |   2396   |    788    |    200   |  596|
|same | gzipped   |          |  160   |   548  |         |   1700   |    728    |    160   |  272|
|1JZ8 | P2₁2₁2₁   | 794899   |        | 43480  |         |          |  46072    |  11520   |26384|
|same | gzipped   |          |        | 30068  |         |          |  42616    |   7164   |18664|
|2V01 | P1        |   8219   |  324   |   456  |         |          |    476    |    120   |  652|
|same | gzipped   |          |   60   |   312  |         |          |    440    |     60   |  228|
|3TWY | P3₂21     |  28339   | 3040   |  1556  |         |          |   1748    |    440   | 2284|
|same | gzipped   |          |  672   |  1076  |         |          |   1604    |    168   | 1472|
|4ZHD | P4₁2₁2    |  50214   | 6820   |  2752  |         |   7776   |   2484    |    624   | 2244|
|same | gzipped   |          | 1432   |  1924  |         |   1868   |   2308    |    316   | 1436|


Conclusions:

* It matters what program is used to make a CCP4 map.

* Do not bother compressing 4-byte-float maps that are not redundant.
  For instance, 4ZHD CCP4/coot map is 2484, 2308, 2352 and 2276kb
  for uncompressed, gzipped, bzip2-ed and xz-ed files.

* Brick layout of the DSN6 format (each brick has 8x8x8 grid points)
  can make it harder to compress.

* Maybe we do not need so many grid points? (but I'm not going to look into it)

* We need to implement reading MTZ files and FFT.
