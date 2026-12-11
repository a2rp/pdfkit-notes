# 20. Encryption and document permissions

PDFKit can create password-protected PDFs and specify viewer permissions. A user password can be required to open a file; an owner password can control permissions such as printing, copying, and form filling. The options are supplied when constructing `PDFDocument`.

```js
const doc = new PDFDocument({
  userPassword: process.env.PDF_USER_PASSWORD,
  ownerPassword: process.env.PDF_OWNER_PASSWORD,
  permissions: {
    printing: 'lowResolution',
    copying: false,
    modifying: false,
    annotating: true,
    fillingForms: true,
    contentAccessibility: true,
  },
});
```

Never hard-code passwords in source code or commit them. Load secrets from an approved secret store, and plan how recipients receive them securely. Check the PDFKit documentation for supported PDF versions and encryption choices in your installed release.

Important limitation: a PDF file cannot force every viewer to honor permission flags. Once decrypted, a viewer may have access to the content. Password protection is not a complete data-loss prevention or access-control system. Do not distribute confidential data to people who should not be able to obtain it; use secure delivery, authorization, and retention controls.

Use encryption only when it supports a clear workflow. Test opening, printing, accessibility, and form filling in common viewers. Do not disable accessibility operations without a strong reason.

## Practice

1. **Exercise:** Which option can require a password when the reader opens the PDF?
2. **Challenge:** Do permission flags guarantee that decrypted data cannot be copied?

### Answers

1. `userPassword`.
2. No. PDF viewers may not enforce restrictions; encryption/permissions are not a substitute for controlling distribution of sensitive data.

### Further reading

- [PDFKit encryption and permissions](https://pdfkit.org/docs/getting_started.html)
