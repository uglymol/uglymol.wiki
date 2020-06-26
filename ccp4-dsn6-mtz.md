## Electron density file formats: CCP4, DSN6 or MTZ?

trade-offs to consider when picking the format for web app

### mtz

The most popular reflection data format. It stores map coefficients.
A program that uses it must perform FFT to calculate the actual map.
It is supported by almost all desktop crystallographic programs.
UglyMol uses [mtz module in WebAssembly](https://www.npmjs.com/package/mtz),
which is developed as part of [Gemmi](https://github.com/project-gemmi/gemmi/tree/master/wasm/mtz)
with [PocketFFT](https://gitlab.mpcdf.mpg.de/mtr/pocketfft) for FFT.


### DSN6 / O maps
Rarely used today.
The format has brick layout (each brick has 8x8x8 points) that minimizes disk reads
if the application supports reading of individual tiles.
Another advantage is small size – only 1 byte per grid point.
Nat Echols implemented reading DSN6 files in xtal.js; it was inherited by UglyMol.
Unlike CCP4 mode 0, the format defines how the bytes are scaled to get the real values.

### CCP4/MRC map – mode 2
The most popular map format. Grid points are set as 4-byte floats, so the map size can be 4 times larger than DSN6.

On the other hand the format has place for space-group and *symmetry records*,
so the map for the whole unit cell may be written as 1/Nth of the grid points in the cell and N symmetry records.
It is written in this way when you open MTZ file in Coot and do File > Export Map.
Note that some programs ignore the symmetry transformations.

### CCP4/MRC map – mode 0
Like mode 2, but grid values are given as bytes – signed chars.
In MX such maps are widely used only for 0/1 masks.
To use it for density, we need to scale the map values to the -128..127 range.

We wrote a script
[mapmode2to0](https://github.com/uglymol/uglymol/blob/master/tools/mapmode2to0)
to converts maps in mode 2 to mode 0. It scales the values linearly: minimum -> -128, maximum -> 127.
Programs other then UglyMol won't scale it back, but the values relative to rmsd should be correct.
Note: only [recent versions](https://github.com/pemsley/coot/issues/15)
of Coot and CCP4MG read these files correctly.

### CCP4/MRC map – other modes
Not used in macromolecular crystallography, but picked up for cryoEM,
see [a paper about MRC2014 extensions](http://dx.doi.org/10.1016/j.jsb.2015.04.002).
I haven't seen any JavaScript implementation handling modes other than 2 and 0.


## Size comparison

I didn't want to overdo it, so I picked only 5 examples. I used:
* MTZ, CCP4 and DSN6 maps from [EDS](http://eds.bmc.uu.se/eds/),
* Coot and mapmode2to0 to convert the MTZ file to CCP4 files with symmetry operations, as as described above,
* CCP4 *cad* to make the MTZ file smaller – leaving only h,k,l and 4 columns used for maps.
* and gzip (without any flags) to check the compressed sizes.

Notes:

* Two map files (normal and diff) are needed in place of a single MTZ file.
* The size of MTZ depends on the columns included.
  MTZ files from EDS have 14 columns, from PDB\_REDO – 13 columns.
* EDS and [PDBj](http://pdbj.org/edmapViewer_molmil?pdbid=4ZHD),
  as well as popular fft+mapmask combo
  generate CCP4 maps around the molecule.
  Clipper/coot – maps for the asymmetric unit that the viewer can expand by symmetry records.
* Grid spacing (sampling interval) depends on the program used to generate the map,
  but both Coot/Clipper and EDS produce files with similar sampling.
  Clipper by default,
in [clipper::Grid_sampling::init](http://www.ysbl.york.ac.uk/~cowtan/clipper/doc/classclipper_1_1Grid__sampling.html#a61d677620e87144d700497211b3b4ca5),
  picks the fastest to FFT spacings between resol/3 and resol/6.
  I haven't checked what other programs do.

Sizes are in kB.

|PDBID|space group|num. refl.|  MTZ   |small MTZ|CCP4 (PDBe)|CCP4 (EDS)|CCP4 (coot)|CCP4 (m.0)| DSN6|
|-----|-----------|---------:|-------:|--------:|----------:|---------:|----------:|---------:|----:|
|1MRU | P12₁1     |  14335   |   788  |    396  |    1967   |    2052  |    788    |    200   |  596|
|     | gzipped   |          |   548  |    228  |    1355   |     404* |    728    |    160   |  272|
|1JZ8 | P2₁2₁2₁   | 794899   | 43480  |  21740  |  102695   |  102696  |  46072    |  11520   |26384|
|     | gzipped   |          | 30068  |  12908  |   95360   |   27240* |  42616    |   7164   |18664|
|2V01 | P1        |   8219   |   456  |    228  |    2292   |    2356  |    476    |    120   |  652|
|     | gzipped   |          |   312  |    136  |     755   |     208* |    440    |     60   |  228|
|3TWY | P3₂21     |  28339   |  1556  |    780  |    8121   |    8124  |   1748    |    440   | 2284|
|     | gzipped   |          |  1076  |    456  |    6280   |    1824* |   1604    |    168   | 1472|
|4ZHD | P4₁2₁2    |  50214   |  2752  |   1380  |    7711   |    7776  |   2484    |    624   | 2244|
|     | gzipped   |          |  1924  |    804  |    7188   |    1868* |   2308    |    316   | 1436|


\* CCP4 maps from EDS compressed surprisingly well.
Checking distribution of all values in the file:

    hexdump -v -s1024 -e '/4 "%+f\n"' 4zhd.ccp4 | sort -n | uniq -c

shows that the file has only 188 distinct values,
so it is probably just expanded DSN6 maps.
Normal ccp4 files with full 4-byte float precision would have
the same uncompressed size, but bigger compressed size.

Conclusions:

* Do not bother compressing 4-byte-float maps from clipper/coot.
  For instance, a map for 4ZHD is 2484, 2308, 2352 and 2276kb
  for uncompressed, gzipped, bzip2-ed and xz-ed file, correspondingly.

* Maybe we do not need so many grid points? (but I'm not going to look into it)

* If two maps are shown, the smallest map files (1-byte values, only asu) have comparable size with the small mtz file (which is normal mtz but with only necessary columns). Since such map files have reduced precision and are less portable, it's better to use mtz files directly.

## Appendix. Repositories of el. den. maps

All recent PDB entries have structure factors deposited.
Getting map coefficients from structure factors is not straightforward.
The usual way is to run a refinement program for _0 cycles of refinement_,
which means using a refinement program without doing any refinement.
But the obtained coefficients depend on the choice of refinement program and on the options used to run this program.

Here are ready-to-use maps, but keep in mind that they are generated in an arbitrary ways (usually without clearly stating it):

* EDS – variety of formats – now retired and [moved to PDBe](http://www.ebi.ac.uk/pdbe/eds).
* PDBe – MTZ and CCP4 files – they seem to be generated differently than in EDS, but they also use Refmac.
* PDBj – CCP4 files on [FTP](ftp://ftp.pdbj.org/edmap/ccp4/) for [EDM viewer](http://pdbj.org/help/edm-viewer).
  Also generated by Refmac (?).
* RCSB PDB – since recently maps are provided in MTZ and DSN6 formats.  
  The [help page](https://www.rcsb.org/pages/help/edmaps) says that maps
  are calculated using a program called DCC, but DCC is just a simple script
  that runs Refmac.  
  The DSN6 files are "normalized" (values are in rmsd not in e/A^3, and that's intentional),
  so they are less useful as they lack the information about
  [absolute el. density level](https://www.jiscmail.ac.uk/cgi-bin/webadmin?A2=coot;720165a1.1511).
* PDB_REDO – MTZ files on the server, available via http or rsync. It uses Refmac as well.

The differences between programs and options are in several places, including:
* placing hydrogens (even if hydrogen positions are explicitly given in a file, some programs will discard and re-add them) ,
* wavelength-dependent part of the scattering (*f'*) – either added or ignored by default (if the wavelength is not known it's for sure ignored),
* bulk solvent correction (and scaling, which is normally performed together with the correction),
* including or not amplitudes from the *free set* in the map calculation,
* [IMPORTANT] filling of missing reflections – trade-off between the map quality and bias

(I didn't write about the twinning because I've never looked into it)

Because of all these details, the depositors can include their map coefficients in the mmCIF file.
Unfortunately, these coefficients are ignored in all the resources listed above.
But you can still download an mmCIF file and convert it to MTZ yourself (e.g. ``gemmi cif2mtz in.cif out.mtz``).
