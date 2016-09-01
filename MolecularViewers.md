## Web-based molecular graphics programs

##### that you should use instead of UglyMol
#### if you need pretty graphics or if you don't care about electron density

(I haven't spent a lot of time with these program, so take my comments below with a grain of salt.)

* [NGL](https://github.com/arose/ngl) - rich UI and plenty of features, now being developed in RCSB,
* [3Dmol](https://github.com/3dmol/3Dmol.js) - also a lot of features, lightweight, full-featured API,
* [JSmol](http://wiki.jmol.org/index.php/JSmol) - JMol translated to JavaScript. Works without WebGL. The most popular viewer on the web.
* [Molmil](https://github.com/gjbekker/molmil) - from PDBj. No dependencies.
* [LiteMol](https://github.com/dsehnal/LiteMol) - announced by PDBe in 08/2016. Written in TypeScript.

Also worth knowing about:

* [GLmol](https://github.com/biochem-fan/GLmol) -
  the first WebGL viewer (unless [jolecule](https://github.com/boscoh/jolecule) was the first one?),
  started in 2011,
  with [experimental](https://webglmol.osdn.jp/mapviewer/map.html) support for el. den. visualization.
  Many newer ones are based on it -
  [iview](http://istar.cse.cuhk.edu.hk/iview/), [icn3d](https://github.com/ncbi/icn3d), partly 3Dmol,
* [pv](https://github.com/biasmv/pv) - lightweight viewer started in 2013, stylish cartoons, no support for el. den.
* [Speck](https://github.com/wwwtyro/speck) - specialized in ambient occlusion. Reads only XYZ format.
* [xtal.js](https://github.com/natechols/xtal.js/) - aimed at crystallographers, UglyMol was started as its fork.

And if you don't mind Java applets:
* [AstexViewer](http://openastexviewer.net/) - good for viewing electron density,
* [JMol](http://www.jmol.org/) - one of the most popular desktop viewers works also as an applet.


## Size comparison

Javascript assets are usually served minified and gzipped, so we only compare the minified-gzipped versions.

Note that all sizes are small comparing with [sizes of electron density maps](ccp4-dsn6-mtz).

Most of the viewers are also small comparing with the size of three.js (122KB as of r80, can be reduced by using ES2015 modules and tree-shaking, but not below ~75KB).

| Project  | Net KB  | Major Dependencies | Total KB  |
| -------- | -------:|--------------------|----------:|
| pv       |    <45  | gl-matrix          |        45 |
| Molmil   |     68  | none?              |        68 |
| UglyMol  |     20  | three              |        95 |
| 3DMol    |     76  | jquery             |       109 |
| iCn3D    |     86  | three, jquery      |      ~200?|
| NGL      |      ?  | three              |       253 |
| LiteMol  |      ?  | three, react, typescript | >500? |
| JSmol    |    42+?*| jquery             |         * |

<sup>\* JSmol.min.nojq.js is only 42KB gzipped, but requires much bigger dynamically loaded resources.</sup>