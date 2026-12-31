# embedding it

`sketch.js` does not start itself. It puts an instance-mode factory on
`window.albersSketch`, so the page that loads it decides when to run it and
keeps the handle to stop it:

```js
const instance = new p5(window.albersSketch, document.getElementById('albers-container'));
instance.remove();   // on teardown
```

`index.html` does this, and so does the Albers post on bobbymeyer.com, which
loads this same file from this deploy rather than keeping a copy. Renaming the
global, starting the sketch from this file, or requiring a p5 the post does not
load will break that post.
