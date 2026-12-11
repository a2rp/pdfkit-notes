# 29. Security and safe input handling

PDF generation often combines user data, files, and web requests. Treat all three as untrusted. Validate required fields and lengths, escape or normalize text according to your data rules, and restrict image/font paths to an application-owned directory. Do not let a request choose arbitrary filesystem paths or overwrite arbitrary output files.

In a server application, authorize the user before producing a private report. Add limits for row counts, text length, image size, generation time, and concurrent jobs. These controls prevent accidental resource exhaustion as well as abuse. Use fixed or generated filenames; do not copy an unchecked user string into a response header.

Keep secrets out of PDFs and logs unless they are required. PDF password permissions do not guarantee that every reader will prevent copying after decryption. For sensitive documents, protect the download endpoint, use secure transport, minimize retained files, and define expiration/retention rules.

Avoid loading arbitrary remote URLs as images. A server-side PDF endpoint that fetches user-controlled URLs can create server-side request forgery risks. If remote assets are necessary, allow-list hosts, validate redirects and content type, limit download size and time, and use network controls.

## Practice

1. **Exercise:** Why should a user not be allowed to select any server file as an invoice logo?
2. **Challenge:** Name three resource limits for a public PDF-generation endpoint.

### Answers

1. A malicious path could expose private files or trigger unintended filesystem access. Use an allow-listed asset directory.
2. Maximum input rows, maximum image bytes, generation timeout, file size cap, and concurrent job limit are examples.

### Further reading

- [PDFKit images](https://pdfkit.org/docs/images.html)
- [Node.js security best practices](https://nodejs.org/en/learn/getting-started/security-best-practices)
