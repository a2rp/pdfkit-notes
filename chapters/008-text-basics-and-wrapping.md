# 8. Text basics and wrapping

The `text()` method writes text. With no fixed coordinates, text participates in document flow: it starts at the current text position, wraps to the available width, and moves the position down. This is convenient for paragraphs.

```js
doc.fontSize(18).text('A heading');
doc.moveDown(0.5);
doc.fontSize(11).text(
  'This paragraph wraps inside the page margins. Add enough words to see it continue on the next line.'
);
```

For a fixed box, pass coordinates and a width:

```js
doc.text('This label is placed in a fixed area.', 72, 180, {
  width: 220,
  align: 'left',
});
```

Common options include `width`, `height`, `align`, `lineGap`, `characterSpacing`, and `ellipsis`. Use `doc.fontSize(...)` and `doc.font(...)` to choose the typeface and size. You can measure text with helpers such as `widthOfString()` when you need to align a label or calculate a column, but rendered output should still be inspected.

A long text flow can create pages automatically when `bufferPages` is not being used to control page buffering. Automatic breaks are useful, but they do not know whether a heading should stay with the next paragraph. Later chapters cover pagination patterns. For literal user text, sanitize/validate according to your output requirements and choose fonts that contain the needed characters.

## Practice

1. **Exercise:** Write a heading followed by a paragraph with half a line of spacing.
2. **Challenge:** Which option would make a paragraph wrap to a 250-point-wide area?

### Answers

1. `doc.fontSize(18).text('Heading'); doc.moveDown(0.5); doc.fontSize(11).text('Paragraph text.');`
2. `doc.text(paragraph, { width: 250 });` (with flow position omitted).

### Further reading

- [PDFKit text documentation](https://pdfkit.org/docs/text.html)
