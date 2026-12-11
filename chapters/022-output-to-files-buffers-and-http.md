# 22. Output to files, buffers, and HTTP

PDFKit writes to a stream, so you can choose the destination for the same document. For a local file, pipe to a writable file stream and wait for `finish` (Chapter 5). For a server response, pipe to the response object after setting appropriate headers.

```js
app.get('/report.pdf', (req, res, next) => {
  try {
    res.setHeader('Content-Type', 'application/pdf');
    res.setHeader('Content-Disposition', 'inline; filename="report.pdf"');

    const doc = new PDFDocument();
    doc.on('error', next);
    doc.pipe(res);
    doc.text('Server-generated report');
    doc.end();
  } catch (error) {
    next(error);
  }
});
```

In a real web framework, confirm its response and error-handling conventions. Do not write a second response after PDF bytes have already been sent. Validate authorization before generating a sensitive report, and avoid placing untrusted user input in the filename header.

To create a Buffer, collect stream chunks and combine them after the document ends:

```js
const chunks = [];
doc.on('data', (chunk) => chunks.push(chunk));
const finished = new Promise((resolve, reject) => {
  doc.on('end', () => resolve(Buffer.concat(chunks)));
  doc.on('error', reject);
});
// Add document content, call doc.end(), then await finished.
```

Buffering holds the complete PDF in memory. For large files, prefer streaming to a file or response when possible. Always handle stream errors and set content type to `application/pdf` for HTTP output.

## Practice

1. **Exercise:** Which MIME type should an HTTP PDF response use?
2. **Challenge:** Why can collecting every chunk into a Buffer be a problem for a very large report?

### Answers

1. `application/pdf`.
2. The full PDF occupies memory at once; streaming can reduce peak memory.

### Further reading

- [PDFKit getting started: output streams](https://pdfkit.org/docs/getting_started.html)
- [Node.js streams](https://nodejs.org/api/stream.html)
