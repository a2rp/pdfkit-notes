# 14. SVG paths and vector assets

PDFKit can draw SVG path data through its path API. An SVG path is a compact sequence of drawing commands such as move, line, and curve. This can reuse a simple icon path without rasterizing it into a blurry bitmap.

```js
const check = 'M 10 30 L 25 45 L 55 10';
doc.save();
doc.translate(60, 60);
doc.path(check).lineWidth(4).stroke('#248a52');
doc.restore();
```

The path coordinates are interpreted as drawing coordinates; scale and position them deliberately. A path alone does not include all SVG features. Complex SVG files may contain unsupported styling, text, filters, gradients, external images, or CSS. Test each asset and convert complex artwork to a supported representation if necessary.

Keep SVG sources trusted and controlled. Never assume that arbitrary user-provided vector markup is harmless. Prefer simple path strings shipped with the application. For an image asset that does not need to remain vector, a prepared PNG or JPEG may be easier to support; PDFKit’s image API handles those formats.

When comparing formats, consider crispness, file size, rendering compatibility, and accessibility. A visual path may need an accompanying label or accessible structure when it carries meaning.

## Practice

1. **Exercise:** What does `M` generally do in an SVG path?
2. **Challenge:** Name one reason a complex external SVG may not render exactly as expected.

### Answers

1. It moves the path’s current point without drawing a line.
2. The SVG may use features or styles that PDFKit’s SVG path support does not implement, such as filters or external resources.

### Further reading

- [PDFKit vector graphics and SVG paths](https://pdfkit.org/docs/vector.html)
- [PDFKit image formats](https://pdfkit.org/docs/images.html)
