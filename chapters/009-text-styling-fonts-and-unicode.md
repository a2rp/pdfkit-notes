# 9. Text styling, fonts, and Unicode

Text styling makes a document easier to scan. Set the current font and size before writing:

```js
doc.font('Helvetica-Bold').fontSize(20).fillColor('#17324d');
doc.text('Monthly summary');
doc.font('Helvetica').fontSize(11).fillColor('#222222');
doc.text('Revenue increased this month.');
```

Standard PDF fonts include the familiar Helvetica, Times, and Courier families. For branding or language coverage, embed a supported font file such as TTF or OTF:

```js
doc.registerFont('Body', 'fonts/Roboto-Regular.ttf');
doc.registerFont('Heading', 'fonts/Roboto-Bold.ttf');
doc.font('Heading').text('Custom heading');
doc.font('Body').text('Text using the embedded typeface.');
```

A font must contain the characters you need. Check diacritics, symbols, and non-Latin scripts in the generated PDF; a missing glyph may appear as a box. Embedding a font can increase file size, and licensing terms may restrict embedding or redistribution. Confirm the font license before shipping it.

For rich text in one paragraph, use `continued: true` to keep wrapping state across calls:

```js
doc.font('Helvetica').text('Total: ', { continued: true });
doc.font('Helvetica-Bold').text('$42.50');
```

The current text style persists until you change it, so reset font, size, and color when moving between sections. Avoid very small text and low contrast.

## Practice

1. **Exercise:** Write `Important` in bold and then switch back to a regular font.
2. **Challenge:** Why can a custom font help with international text, and what must you verify?

### Answers

1. `doc.font('Helvetica-Bold').text('Important'); doc.font('Helvetica').text('Regular text');`
2. It may include glyphs missing from a standard font. Verify character coverage, rendering in readers, embedding support, and the font’s license.

### Further reading

- [PDFKit text and font documentation](https://pdfkit.org/docs/text.html)
