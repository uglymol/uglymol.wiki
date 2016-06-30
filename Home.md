# F.A.Q.

### Can I have pretty molecular graphics?

Yes, but not in UglyMol. Try other web-based macromolecular viewers:
* [3Dmol](https://github.com/3dmol/3Dmol.js),
* [NGL](https://github.com/arose/ngl),
* [jsmol](http://wiki.jmol.org/index.php/JSmol),
* [pv](https://github.com/biasmv/pv),
* [GLmol](https://github.com/biochem-fan/GLmol).

And if you don't mind Java applets, also:
* [AstexViewer](http://openastexviewer.net/) -- good for viewing electron density!
* [JMol](http://www.jmol.org/).

### Where is a menu in the viewer?

It could be added, either to UglyMol itself or to a web app that embeds UglyMol.
The current keyboard driven approach is inspired
by excellent [AtomEye](http://li.mit.edu/A/Graphics/A/) viewer.

### Why sulphur color is different than in Coot?

Mimicking Coot makes switching between desktop and browser easier,
but it is not the goal in itself. UglyMol intentionally differs from Coot
in a few details:

* Sulphur is more green - it is hardly different from yellow C in Coot.

* Coot has colors only for H, C, N, O and S - all the rest is in the same
  default color. We also set colors for Mg, P, Cl, Ca, Mn, Fe, Ni.

* Middle mouse button: centering on atom is performed when the mouse button
  is released (in coot - when it is pressed), and only if you do not move
  the mouse when the button is pressed. Otherwise it is interpreted as panning.

* We use Shift-I for "rocking", not Ctrl-R.
