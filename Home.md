# F.A.Q.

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

### Can I have pretty molecular graphics?

Not in UglyMol, but you have plenty of alternatives - [our recommendations are here](/MolecularViewers).

### Why no menu in the viewer?

It could be added, either to UglyMol itself or to a web app that embeds UglyMol.
We need to gather more feedback what people think.

The current keyboard driven approach is inspired
by the excellent [AtomEye](http://li.mit.edu/A/Graphics/A/) viewer.

### What electron density map format should I use?

This may change soon. Currently we support CCP4 maps in mode 2 (the most popular mode) and DSN6 format.
We'd like to add read directly MTZ files, and support also CCP4 maps in mode 0 (4x smaller files).

### How to add it to my website?

You only need concatenated file uglymol.js and its only dependency [three.js](https://github.com/mrdoob/three.js/)
(version as listed in [package.json](https://github.com/uglymol/uglymol/blob/master/package.json)).

If you use npm, `npm i uglymol` should get both (and some extra files).

And you need some HTML - see the examples on [UglyMol website](http://uglymol.github.io/).

The project is in early stage - let us know if something doesn't work.

### How to modify UglyMol?

- Clone or download it [from Github](https://github.com/uglymol/uglymol),
- `npm install` in the uglymol directory grabs all dependencies,
- `npm run download-data` downloads files used in examples and tests,
- after editing files in `src/` check if dev.html still works (if you want to run it in Chrome as `file://` you need to start the browser with option `--allow-file-access-from-files`),
- `npm run build` will run eslint, tests, concatate and minify files.
