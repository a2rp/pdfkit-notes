# 26. Performance and large PDFs

PDFKit streams document bytes as it generates them, which can avoid holding the entire finished PDF in memory. A destination stream can apply backpressure so a fast producer does not overwhelm a slower writable destination. Buffering all pages or collecting all output chunks uses more memory and should be deliberate.

For a large document:

- Stream directly to a file or HTTP response when possible.
- Avoid reading large images repeatedly; resize source images to the output need.
- Keep page buffers and in-memory arrays bounded.
- Batch or paginate application data instead of loading it all at once.
- Measure generation time, peak memory, output size, and destination throughput.

A simple file output is still streamed:

```js
const output = fs.createWriteStream('large-report.pdf');
doc.pipe(output);
// Add content in a controlled loop or from an async data source.
doc.end();
```

The document object may keep state and resources, so streaming the output alone does not guarantee low memory if your code stores every row or enables page buffering. Test with realistic data and slow output destinations. Apply request limits and timeouts in web services so an attacker cannot trigger unlimited PDF generation.

## Practice

1. **Exercise:** Name two ways to reduce memory use for a large PDF.
2. **Challenge:** If output is streamed but you keep every database row in a giant array, is memory bounded?

### Answers

1. Stream directly to the destination; avoid buffering all pages; process rows in batches; resize images; avoid collecting all output chunks.
2. No. The input array itself can consume large memory. Stream or paginate input too.

### Further reading

- [PDFKit streams and output](https://pdfkit.org/docs/getting_started.html)
- [Node.js stream backpressure](https://nodejs.org/api/stream.html)
