# 3. Installation and project setup

Create a new folder for a learning project, open a terminal in that folder, and initialize npm:

```sh
mkdir pdfkit-playground
cd pdfkit-playground
npm init -y
npm install pdfkit
```

`npm init -y` creates a basic `package.json`; `npm install pdfkit` adds PDFKit as a project dependency and creates or updates the lockfile. Keep both `package.json` and the lockfile in version control so the project’s dependency versions can be reproduced. Do not commit `node_modules` or secrets.

Create `make-pdf.js` and start with:

```js
const fs = require('node:fs');
const { PDFDocument } = require('pdfkit');

const doc = new PDFDocument();
doc.pipe(fs.createWriteStream('hello.pdf'));
doc.text('Hello from PDFKit');
doc.end();
```

Run it with `node make-pdf.js`, then open `hello.pdf`. If the file is not ready immediately, wait for the output stream’s `finish` event; stream completion is covered next. Use paths relative to the project carefully, especially when your application runs from a different working directory.

For ES modules, import syntax and `package.json` configuration differ. The official getting-started guide documents both CommonJS and ES module usage. Pick one style for the project and use it consistently.

## Practice

1. **Exercise:** Which file records project dependencies and scripts?
2. **Challenge:** Why should the lockfile be committed?

### Answers

1. `package.json` records dependencies, package metadata, and scripts.
2. It records the resolved dependency tree so another install can reproduce the same versions more reliably.

### Further reading

- [PDFKit getting started](https://pdfkit.org/docs/getting_started.html)
- [npm package.json](https://docs.npmjs.com/cli/configuring-npm/package-json)
