# Shares
<!-- to add to the table, copy paste the top line (right below this comment) to the bottom, 
then replace the text with your values -->
| Description | Creator | `editor.p5js` code |
|-|-|-|
| ASCII 6-direction keyboard movement | Korey | [3nA3cA9MP](https://editor.p5js.org/phentos/sketches/3nA3cA9MP) |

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

# Ideas
- Opus Magnum clone
- L system workshop, how to figure out starting axioms