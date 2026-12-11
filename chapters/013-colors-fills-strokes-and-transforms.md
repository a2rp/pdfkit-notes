# 13. Colors, fills, strokes, and transforms

Colors apply to text and vector graphics. `fillColor()` sets the current fill; `strokeColor()` sets the outline color. Transparency can be controlled with opacity methods. Use sufficient contrast and do not rely on color alone to communicate status.

```js
doc.save();
doc.fillColor('#e8f1f8').rect(50, 60, 260, 90).fill();
doc.strokeColor('#245a81').lineWidth(2).rect(50, 60, 260, 90).stroke();
doc.restore();
```

`save()` and `restore()` preserve the current graphics state, including color, line width, and transformations. Transformations such as `translate()`, `rotate()`, and `scale()` change how following drawing commands are positioned. Restore the state when finished so later content is not unexpectedly moved or scaled.

```js
doc.save();
doc.translate(180, 240);
doc.rotate(15);
doc.rect(-40, -20, 80, 40).fill('#f0b34c');
doc.restore();
```

The rectangle is drawn around the translated origin and rotated. Transforms are powerful but can confuse coordinates; build the shape without transforms first, then add one change at a time. Avoid opacity or line widths that make printed text hard to read.

## Practice

1. **Exercise:** Draw a blue filled circle with a dark outline.
2. **Challenge:** Why wrap a rotated badge in `save()` and `restore()`?

### Answers

1. `doc.fillColor('blue').strokeColor('#222').circle(100, 100, 25).fillAndStroke();`
2. The transform and style should affect only the badge, not later page content.

### Further reading

- [PDFKit vector graphics: color and transformations](https://pdfkit.org/docs/vector.html)
