# 12. Vector graphics and paths

Vector graphics are drawn from paths and shapes rather than a fixed grid of pixels, so they can scale cleanly. PDFKit offers methods for lines, rectangles, circles, rounded rectangles, curves, and paths. Drawing methods are chainable.

```js
doc.moveTo(50, 100)
  .lineTo(220, 100)
  .lineTo(220, 180)
  .closePath()
  .stroke('#245a81');

doc.circle(100, 260, 28).fill('#e9a23b');
doc.rect(150, 230, 100, 60).stroke('#333333');
```

A path can be filled, stroked, or both. A stroke draws the outline; a fill colors the interior. `moveTo()` positions the path cursor, while `lineTo()`, `bezierCurveTo()`, and `quadraticCurveTo()` extend it. `closePath()` joins the last point to the first. Use small coordinate examples first, then build a chart or icon from repeated shapes.

For a simple bar chart:

```js
const values = [30, 55, 40];
values.forEach((value, index) => {
  doc.rect(60 + index * 55, 350 - value, 30, value).fill('#3f83b7');
});
```

The bars grow upward because their y coordinate is `350 - value`. Label them in a separate step. Keep graphics within the page and use color and labels so meaning does not depend on color alone.

## Practice

1. **Exercise:** Draw a 100-by-40-point outlined rectangle.
2. **Challenge:** Which operation fills a circle with orange?

### Answers

1. `doc.rect(50, 50, 100, 40).stroke();`
2. `doc.circle(100, 100, 20).fill('orange');`

### Further reading

- [PDFKit vector graphics documentation](https://pdfkit.org/docs/vector.html)
