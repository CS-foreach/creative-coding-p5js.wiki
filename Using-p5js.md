# Shares & Ideas
<!-- to add to the table, copy paste the top line (right below this comment) to the bottom, 
then replace the text with your values -->
| Description | Creator | `editor.p5js` code |
|-|-|-|
| ASCII 6-direction keyboard movement | Korey | [3nA3cA9MP](https://editor.p5js.org/phentos/sketches/3nA3cA9MP) |
| L systems | Korey | [ADUzdPtx8](https://editor.p5js.org/phentos/sketches/ADUzdPtx8) |
| Opus Magnum clone | !? | !? |
| LED Light Grid |  Dr. Em | [light grid](https://editor.p5js.org/emily0/sketches/RDIQn-_li)

# Snippets
### Maximize board size
"Maximize" the board and focus it. Automatically adjust to the window size.
```js
function setup() {
  /* snip */
  this.focus();
}

function windowResized() {
  resizeCanvas(window.innerWidth, window.innerHeight);
}
```
Usage notes: 
- [`windowResized`](https://p5js.org/reference/#/p5/windowResized)
  - called repeatedly during the resize (not just when it "finishes")
  - has an optional `Event` parameter
- [`resizeCanvas`](https://p5js.org/reference/#/p5/resizeCanvas)
  - clears the board then calls `draw()` 
  - to not call `draw()`, pass the optional third argument `NoRedraw=true` (the canvas is still cleared)

### Output a `.gif`
![particles](https://github.com/CS-foreach/Creative-Coding-P5/assets/40075433/6072c064-6ad3-4e20-83f4-32b70103e34f)

Use `saveGif('yourFileName', durationInSeconds)`. To autorecord, put it in `setup()`. For a keypress, add it to `keyPressed()`.

Usage notes:
- It uses the sketch's framerate, not actual time. With the default fps of 60 a "5 second" gif would be however long it takes to capture 300 (60 * 5) frames. See: [`frameRate()`](https://p5js.org/reference/#/p5/frameRate)
- The above gif is from [Simulate Particle](https://editor.p5js.org/p5/sketches/Simulate:_Particle)

### *FIXED?* Bug: loadImage doesn't work on new images after duplicating
Problem: After duplicating the sketch, you can't load in new pictures. The images that came from the original sketch(that already work) will still work, but new images uploaded by the user will not.

How to fix:

Create a NEW folder, then upload the image into that folder. (Don't rename the image before trying it)
If it works now, then try uploading the image into assets and trying again.
After you complete the first two steps, all images should load in properly now.

(I tested this 3 times and it only works after you create a new folder, then upload it in the new folder, then try reuploading it normally)

[My sketch](https://editor.p5js.org/nlchung/sketches/9FnKrSq6M)