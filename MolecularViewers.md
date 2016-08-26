## Web-based molecular graphics programs

##### that you should use instead of UglyMol if you need pretty graphics or if you don't care about electron density

I haven't spent a lot of time with these program, so take my comments below with a grain of salt.

Recommended (all have some support for el. den. maps):
* [NGL](https://github.com/arose/ngl) - rich UI and plenty of features,
* [3Dmol](https://github.com/3dmol/3Dmol.js) - also a lot of features, lightweight, full-featured API,
* [JSmol](http://wiki.jmol.org/index.php/JSmol) - JMol translated to JavaScript (no WebGL), the most popular viewer on the web.

Also important (generally less features):
* [GLmol](https://github.com/biochem-fan/GLmol) -
  the first WebGL viewer (unless [jolecule](https://github.com/boscoh/jolecule) was the first one?),
  started in 2011,
  with [experimental](https://webglmol.osdn.jp/mapviewer/map.html) support for el. den. visualization.
  Many newer ones are based on it -
  [iview](http://istar.cse.cuhk.edu.hk/iview/), [icn3d](https://github.com/ncbi/icn3d), partly 3Dmol,
* [pv](https://github.com/biasmv/pv) - started in 2013, lightweight (doesn't use three.js),
* [molmil](https://github.com/gjbekker/molmil) - new (started in 2015?), interesting development from PDBj. No dependencies. Can show el.den. maps.
* [LiteMol](https://github.com/dsehnal/LiteMol) - used by PDBe, just announced (08/2016)

And if you don't mind Java applets:
* [AstexViewer](http://openastexviewer.net/) - good for viewing electron density,
* [JMol](http://www.jmol.org/) - one of the most popular desktop viewers works also as an applet.
