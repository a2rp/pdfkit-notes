# 21. Using PDFKit in the browser

PDFKit provides a browser build that can be bundled for a web application. Browser output differs from Node output: the browser has no Node filesystem, so you cannot use `fs.createWriteStream()` as the destination. Fonts also need attention. Current PDFKit browser documentation describes registering standard font data or providing font bytes before using those fonts.

A typical browser flow is:

1. Import `PDFDocument` from the package using your bundler.
2. Register the fonts needed by the browser build.
3. Create a document and add content using the same drawing API.
4. Collect output as a `Blob` or bytes, then display or download it.

PDFKit documents experimental output helpers such as `toBlob` and `toBytes` under `pdfkit/output`. Because they are marked experimental in the current docs, pin your dependency and check the API for your installed version before using them in production.

Browser code runs on a user’s device. Do not put database credentials, private signing secrets, or sensitive server-only data in a client bundle. Large document generation can block the interface; consider a Web Worker or server-side generation if documents are complex. Browser support, bundler configuration, and font loading should be tested in the browsers you support.

## Practice

1. **Exercise:** Why does a browser PDF app use a Blob instead of Node’s file stream?
2. **Challenge:** Name one reason to generate a PDF on a server instead of in the browser.

### Answers

1. Browsers do not expose Node’s filesystem stream APIs; a Blob can be displayed or downloaded through browser APIs.
2. To keep secrets/data server-side, handle large generation workloads, or provide consistent controlled output.

### Further reading

- [PDFKit getting started: browser usage and output helpers](https://pdfkit.org/docs/getting_started.html)
