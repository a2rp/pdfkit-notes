# 18. Interactive PDF forms

A PDF form contains fields that a reader can fill in, such as text boxes, checkboxes, radio buttons, combo boxes, and buttons. PDFKit requires `doc.initForm()` before adding form annotations. Choose a readable font before initializing the form, then create fields with unique names.

```js
const doc = new PDFDocument();
doc.font('Helvetica');
doc.initForm();

doc.text('Your name:', 50, 60);
doc.formText('full_name', 130, 55, 240, 28, {
  label: 'Full name',
  value: '',
});

doc.formCheckbox('accept_terms', 50, 110, 18, 18, {
  label: 'Accept terms',
});
```

The method names and accepted options are documented by PDFKit; check the current forms guide for exact behavior. Different PDF viewers may render or support form features differently. Test in the viewers your users actually use, and do not use a PDF form as the only way to submit sensitive data unless the receiving workflow is secure.

Forms can have accessibility constraints, and PDFKit’s current accessibility support has limits for annotations and forms. If conformance is required, evaluate the complete output with an appropriate checker and consider a toolchain designed for the required standard. A visually correct field is not automatically accessible or legally compliant.

## Practice

1. **Exercise:** What must be called before adding form fields?
2. **Challenge:** Why test a form in multiple PDF viewers?

### Answers

1. `doc.initForm()`.
2. PDF viewers can differ in support and appearance, so fields may behave differently for users.

### Further reading

- [PDFKit forms](https://pdfkit.org/docs/forms.html)
- [PDFKit accessibility limitations and guidance](https://pdfkit.org/docs/accessibility.html)
