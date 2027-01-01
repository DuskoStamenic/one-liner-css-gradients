# One-Liner CSS Gradients

A gallery and generator for gradient effects that each fit in a single `background-image` declaration. One self-contained HTML file — no build step, no dependencies to install, works offline.

![The Vertical fade gradient filling the left of the screen, with its CSS, controls and the library in a panel on the right](docs/screenshot.png)

## What's in it

Twelve hand-written gradients ship in the library. Pick one and it fills the full height of the screen, with its declaration in the panel beside it and a button to copy it. On smaller screens the gradient sits on top and stays in view while you browse:

```css
background-image: conic-gradient(blueviolet 120deg, lightblue 120deg 240deg, transparent 240deg);
```

Every effect is one declaration. No layering, no pseudo-elements, no SVG — just what `linear-gradient`, `radial-gradient`, `conic-gradient` and their `repeating-` variants can do on their own.

**Generate new** builds an effect that didn't exist before, picking one of sixteen geometry recipes and a fresh colour pair. Generated effects join the library and are marked as such.

**Recolor** re-rolls the colours and nothing else. **Swap** flips which colour fills which slot.

## Why recolor doesn't change the shape

The obvious way to write a gradient generator is to have each recipe emit finished CSS with the colours baked in. That makes recoloring impossible to do properly: to get new colours you have to call the recipe again, and the recipe re-rolls its angles, stops and widths at the same time. A 9° starburst comes back as a 20° one.

So geometry and colour are stored apart. Each effect is a template with two colour slots plus a colour pair:

```js
{
  name: 'Starburst',
  template: 'repeating-conic-gradient({A} 0 9deg, {B} 9deg 18deg)',
  colors: ['lightblue', 'blueviolet']
}
```

Recipes emit templates only — no colour value ever reaches them. Rendering substitutes the pair into the slots. Recolor assigns a new pair and touches nothing else, so the geometry is structurally incapable of drifting: the `9deg` is in the template, and the template is not what changed.

Colour pairs are generated in HSL as one light tone and one deep tone, on an analogous, split-complementary, complementary or monochrome relationship, then converted to hex — the same light/deep contrast as the original `lightblue` → `blueviolet`.

## Using it

Open `index.html` in a browser. That's the whole setup.

| Key | |
|---|---|
| <kbd>←</kbd> <kbd>→</kbd> | previous / next effect |
| <kbd>↑</kbd> <kbd>↓</kbd> | up / down a row in the library |
| <kbd>G</kbd> | generate a new effect |
| <kbd>R</kbd> | recolor the current one |
| <kbd>S</kbd> | swap its two colours |
| <kbd>⌘/Ctrl</kbd> + <kbd>C</kbd> | copy the declaration |

The library filters by name as you type. Arrow keys cycle through the filtered set, not the whole library.

Dark and light themes are in the hamburger menu, along with PNG export and print. The theme follows your OS on first visit and is remembered after that.

## Notes

Where a gradient is transparent — the Pie slice and Donut effects have transparent regions — the preview shows its own surface colour behind it, so you can tell transparency from a painted dark area.

`conic-gradient` and `repeating-conic-gradient` need a reasonably current browser; everything else is long-settled CSS.

Generated effects live in memory only — a reload resets the library to the twelve originals. Copy anything you want to keep.
