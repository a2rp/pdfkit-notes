# PDFKit Notes

A beginner-friendly, hands-on learning path for **PDFKit**, the JavaScript library for generating PDF documents in Node.js and browser applications. These notes progress from a first PDF to text, page layout, images, vector graphics, links, tables, forms, accessibility, security, testing, and complete projects.

> **Scope:** This repository covers the JavaScript PDFKit project documented at [pdfkit.org](https://pdfkit.org/). Apple’s separate PDFKit framework is outside this course.

## Who this course is for

These notes are for learners who want to create PDF files from JavaScript data, such as invoices, receipts, reports, and certificates. Basic JavaScript helps. The early chapters explain the Node.js, npm, and stream ideas needed to follow along.

## How to study

1. Read the chapters in order and type each example into a small project.
2. Use a recent, supported Node.js version and check the official PDFKit docs for the exact version installed in your project.
3. Run each generated PDF in a viewer and inspect page breaks, fonts, links, and images.
4. Attempt every exercise and challenge before checking its answer in the same chapter.
5. Treat sample paths, user text, image files, and output destinations as untrusted input in real applications.

## Course contents

### Getting started

1. [PDF and PDFKit overview](chapters/001-pdf-and-pdfkit-overview.md)
2. [JavaScript, Node.js, and npm prerequisites](chapters/002-javascript-nodejs-and-npm-prerequisites.md)
3. [Installation and project setup](chapters/003-installation-and-project-setup.md)
4. [Your first PDF document](chapters/004-your-first-pdf-document.md)
5. [Document lifecycle and streams](chapters/005-document-lifecycle-and-streams.md)

### Pages, text, and visual content

6. [Document options, page size, and layout](chapters/006-document-options-page-size-and-layout.md)
7. [Coordinates, points, and margins](chapters/007-coordinates-points-and-margins.md)
8. [Text basics and wrapping](chapters/008-text-basics-and-wrapping.md)
9. [Text styling, fonts, and Unicode](chapters/009-text-styling-fonts-and-unicode.md)
10. [Page flow, headers, and footers](chapters/010-page-flow-headers-and-footers.md)
11. [Images and image layout](chapters/011-images-and-image-layout.md)
12. [Vector graphics and paths](chapters/012-vector-graphics-and-paths.md)
13. [Colors, fills, strokes, and transforms](chapters/013-colors-fills-strokes-and-transforms.md)
14. [SVG paths and vector assets](chapters/014-svg-paths-and-vector-assets.md)

### Interactive and structured PDFs

15. [Links and annotations](chapters/015-links-and-annotations.md)
16. [Metadata, outlines, and navigation](chapters/016-metadata-outlines-and-navigation.md)
17. [Tables and structured data](chapters/017-tables-and-structured-data.md)
18. [Interactive PDF forms](chapters/018-interactive-pdf-forms.md)
19. [Accessibility and tagged PDFs](chapters/019-accessibility-and-tagged-pdfs.md)
20. [Encryption and document permissions](chapters/020-encryption-and-document-permissions.md)

### Output, architecture, and reliability

21. [Using PDFKit in the browser](chapters/021-using-pdfkit-in-the-browser.md)
22. [Output to files, buffers, and HTTP](chapters/022-output-to-files-buffers-and-http.md)
23. [Reusable helpers and document templates](chapters/023-reusable-helpers-and-document-templates.md)
24. [Building invoices and receipts](chapters/024-building-invoices-and-receipts.md)
25. [Building reports and multipage documents](chapters/025-building-reports-and-multipage-documents.md)
26. [Performance and large PDFs](chapters/026-performance-and-large-pdfs.md)
27. [Errors, debugging, and troubleshooting](chapters/027-errors-debugging-and-troubleshooting.md)
28. [Testing generated PDFs](chapters/028-testing-generated-pdfs.md)
29. [Security and safe input handling](chapters/029-security-and-safe-input-handling.md)

### Projects and reference

30. [Project: invoice generator](chapters/030-project-invoice-generator.md)
31. [Project: image-rich report generator](chapters/031-project-image-rich-report-generator.md)
32. [Version compatibility and deployment](chapters/032-version-compatibility-and-deployment.md)
33. [Best practices and common pitfalls](chapters/033-best-practices-and-common-pitfalls.md)
34. [Glossary and reference](chapters/034-glossary-and-reference.md)

## Official documentation

- [PDFKit documentation](https://pdfkit.org/docs/getting_started.html)
- [Text](https://pdfkit.org/docs/text.html) · [Images](https://pdfkit.org/docs/images.html) · [Vector graphics](https://pdfkit.org/docs/vector.html)
- [Tables](https://pdfkit.org/docs/table.html) · [Forms](https://pdfkit.org/docs/forms.html) · [Annotations](https://pdfkit.org/docs/annotations.html)
- [Accessibility](https://pdfkit.org/docs/accessibility.html)

## License

These notes are distributed under the MIT License. See [LICENSE](LICENSE).
