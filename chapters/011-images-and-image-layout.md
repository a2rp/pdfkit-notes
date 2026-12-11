# 11. Images and image layout

PDFKit can place supported JPEG and PNG images from a file path, a Buffer, or a data URI. Position an image with coordinates or place it in the current text flow:

```js
doc.image('assets/logo.png', 50, 50, { width: 120 });
doc.image('assets/photo.jpg', { fit: [300, 180], align: 'center' });
```

Providing only `width` or `height` scales the image proportionally. `fit: [width, height]` scales it to fit inside a box without distortion. `cover: [width, height]` fills a box and may crop. Providing both explicit width and height can stretch an image, so use it only when distortion is intended.

Check the image’s dimensions and orientation. Large source images can increase processing time and PDF size; resize appropriately for the page’s intended print or screen use. Keep image paths controlled: do not allow untrusted input to choose arbitrary local files. Catch filesystem errors and test missing or invalid images.

Example with a caption:

```js
const x = 50;
const y = 100;
doc.image('assets/chart.png', x, y, { fit: [260, 150] });
doc.fontSize(9).text('Figure 1: Monthly sales', x, y + 155, { width: 260 });
```

The caption position should account for the actual image box. Verify output in a PDF reader and ensure the image is not clipped by a page boundary.

## Practice

1. **Exercise:** Fit a logo inside a 100-by-60-point box without stretching.
2. **Challenge:** When is `cover` preferable to `fit`?

### Answers

1. `doc.image('assets/logo.png', { fit: [100, 60] });`
2. Use `cover` when the box must be fully filled and cropping edges is acceptable; use `fit` when the entire image must remain visible.

### Further reading

- [PDFKit images documentation](https://pdfkit.org/docs/images.html)
