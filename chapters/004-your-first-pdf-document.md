# 4. Your first PDF document

A PDFKit document is a readable stream. Pipe it to a writable stream such as a file, add content, then call `doc.end()` to tell PDFKit there is no more content. The destination stream emits `finish` when all data has been written.

```js
const fs = require('node:fs');
const { PDFDocument } = require('pdfkit');

const doc = new PDFDocument();
const output = fs.createWriteStream('first.pdf');
doc.pipe(output);

doc.fontSize(24).text('My First PDF', 72, 72);
doc.fontSize(12).text('Created with JavaScript and PDFKit.', 72, 112);

doc.end();
output.on('finish', () => console.log('PDF saved'));
output.on('error', (error) => console.error('Could not save PDF:', error));
```

The `72, 72` values position the first heading. PDF coordinates and points are explained in Chapter 7. The first page is added automatically by default, so the text goes onto that page. `doc.end()` finalizes the PDF structure; omitting it can leave the output incomplete.

Run the script, then inspect the PDF in a reader. Check that the title appears, the file opens, and the output event occurs. If the output is missing, check the current working directory, file permissions, and error event. Keep output filenames controlled by your application rather than trusting arbitrary user-supplied paths.

## Practice

1. **Exercise:** Change the heading to `Weekly Report` and body text to your own sentence.
2. **Challenge:** What is the purpose of `doc.end()`?

### Answers

1. Change the two strings passed to `.text(...)`; rerun the script and open the new PDF.
2. It finalizes the PDF document and ends the readable stream so the destination can finish writing.

### Further reading

- [PDFKit getting started: creating a document](https://pdfkit.org/docs/getting_started.html)
