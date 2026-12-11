# 5. Document lifecycle and streams

PDFKit generates output incrementally. A `PDFDocument` is a readable Node.js stream; `pipe()` connects that stream to a destination. You can pipe to a file, an HTTP response, or another writable stream. Call `doc.end()` after adding every page and object so PDFKit writes the final structure and closes its stream.

```js
const fs = require('node:fs');
const { PDFDocument } = require('pdfkit');

const doc = new PDFDocument();
const output = fs.createWriteStream('report.pdf');
doc.pipe(output);
doc.text('Quarterly report');
doc.end();

output.on('finish', () => console.log('All bytes were written'));
output.on('error', (err) => console.error('Output failed:', err));
```

The sequence matters: create the destination, pipe, add content, and end the document. If you call `end()` too early, later drawing calls cannot add content. If you never call it, the destination may never finish. Attach error handling to the output path because disk and network writes can fail.

The `finish` event belongs to the writable destination and means it has accepted all data. It does not prove every PDF viewer will render the document exactly as intended; open and validate important output. Do not try to read the file before the stream has finished writing.

## Practice

1. **Exercise:** Add a second line before `doc.end()`.
2. **Challenge:** Which event should your file-writing code wait for before reporting completion?

### Answers

1. Add `doc.moveDown().text('Second line');` before `doc.end()`.
2. Wait for the destination writable stream’s `finish` event; also handle its `error` event.

### Further reading

- [PDFKit getting started: streams and output](https://pdfkit.org/docs/getting_started.html)
- [Node.js streams](https://nodejs.org/api/stream.html)
