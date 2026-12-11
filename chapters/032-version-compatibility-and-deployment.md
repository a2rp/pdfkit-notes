# 32. Version compatibility and deployment

PDFKit’s API, browser build, output helpers, and supported PDF features can change between releases. Pin a known dependency version in `package.json` and commit the lockfile. Read release notes before upgrading, especially if you use forms, accessibility, encryption, browser bundling, or experimental output helpers.

A deployment checklist:

1. Install dependencies from the committed lockfile in a clean environment.
2. Ensure fonts and images are packaged at known paths, or registered as bytes.
3. Verify filesystem permissions or HTTP streaming behavior.
4. Run integration tests and open sample PDFs in the supported viewers.
5. Set timeouts, request-size limits, and memory/concurrency limits.
6. Confirm license obligations for PDFKit and every bundled font/image asset.

Do not rely on the current working directory matching your development machine. Resolve asset paths from the application module or configuration. Do not write generated files to a public directory unless that is the intended access policy. For cloud/serverless runtimes, check temporary-storage limits, response timeouts, and stream support.

Keep the PDFKit version and Node.js version compatible. If output is business-critical, compare representative generated PDFs before and after dependency upgrades, and keep an easy rollback path.

## Practice

1. **Exercise:** Why commit the package lockfile?
2. **Challenge:** Name three deployment checks for a PDF service.

### Answers

1. It records dependency resolution so clean installs are more reproducible.
2. Asset paths, output permissions/streaming, Node/PDFKit compatibility, memory limits, timeouts, viewer rendering, and font licensing are examples.

### Further reading

- [PDFKit getting started](https://pdfkit.org/docs/getting_started.html)
- [PDFKit project repository and releases](https://github.com/foliojs/pdfkit)
