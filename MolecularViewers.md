## Web-based molecular graphics programs

##### that you should use instead of UglyMol if you need pretty graphics or if you don't care about electron density

I haven't spent a lot of time with these program, so take my comments below with a grain of salt.

Recommended (all have some support for el. den. maps):
* [NGL](https://github.com/arose/ngl) - rich UI and plenty of features,
* [3Dmol](https://github.com/3dmol/3Dmol.js) - also a lot of features, smaller and faster, full-featured API,
* [JSmol](http://wiki.jmol.org/index.php/JSmol) - JMol translated to JavaScript (no WebGL), the most popular viewer on the web.

Also important (generally less features):
* [GLmol](https://github.com/biochem-fan/GLmol) -
  the first WebGL viewer, started in 2012,
  with [experimental](https://webglmol.osdn.jp/mapviewer/map.html) el. den. visualization.
  Many newer ones are based on it -
  [iview](http://istar.cse.cuhk.edu.hk/iview/), [icn3d](https://github.com/ncbi/icn3d), partly 3Dmol,
* [pv](https://github.com/biasmv/pv) - started in 2013 (the second one chronologically?). Unlike most of others, doesn't use three.js,
* [molmil](https://github.com/gjbekker/molmil) - new, interesting development from PDBj. No dependencies. Can show el.den. maps.

And if you don't mind Java applets:
* [AstexViewer](http://openastexviewer.net/) - good for viewing electron density,
* [JMol](http://www.jmol.org/) - one of the most popular desktop viewers works also as an applet.
