# Shares & Ideas
<!-- to add to the table, copy paste the top line (right below this comment) to the bottom, 
then replace the text with your values -->
| Description | Creator | `editor.p5js` code |
|-|-|-|
| ASCII 6-direction keyboard movement | Korey | [3nA3cA9MP](https://editor.p5js.org/phentos/sketches/3nA3cA9MP) |
| L systems | !? | !? |
| Opus Magnum clone | !? | !? |
| LED Light Grid |  Dr. Em | [light grid](https://editor.p5js.org/emily0/sketches/RDIQn-_li)

![LED light grid](https://media.discordapp.net/attachments/962553626432241674/1204620503059275858/ggggg.gif?ex=65d56544&is=65c2f044&hm=329b3d859d90345ec83794d7cabc674c27b66d53eaf8301ab468bfb491a642a3&=)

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