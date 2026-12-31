# development

## running it locally

Static. Open `index.html`, or serve the folder:

```sh
python3 -m http.server
```

p5 loads from a CDN. Everything else is in `sketch.js`.

## files

| File | Holds |
| --- | --- |
| `index.html` | The page: loads p5 and the sketch, and starts one instance |
| `sketch.js` | The OKLab conversion, the palette, the squares, the grain |

## tech

p5.js from a CDN. No build, no dependencies, no package manager.
