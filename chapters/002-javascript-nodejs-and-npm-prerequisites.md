# 2. JavaScript, Node.js, and npm prerequisites

PDFKit’s Node build runs in Node.js. Node.js runs JavaScript outside a web browser and provides APIs for files and streams. npm is the package manager commonly used to install libraries. You do not need to master all of JavaScript first, but you should recognize variables, functions, arrays, objects, and `require` or `import`.

A small object might hold invoice data:

```js
const invoice = {
  number: 'INV-1001',
  customer: 'Asha Rao',
  total: 42.5,
};

console.log(invoice.customer);
```

An array holds repeated items:

```js
const items = [
  { name: 'Notebook', quantity: 2, price: 4.5 },
  { name: 'Pen', quantity: 3, price: 1.25 },
];
```

A function can calculate a line total:

```js
function lineTotal(item) {
  return item.quantity * item.price;
}
```

Check your installation from a terminal with `node --version` and `npm --version`. If either command is missing, install a supported Node.js release using its official installer, then open a new terminal. Package compatibility changes; check the PDFKit docs and package metadata for your environment.

## Practice

1. **Exercise:** Access the `total` property from the object above.
2. **Challenge:** Calculate the total of the two sample line items using `lineTotal`.

### Answers

1. `invoice.total` returns `42.5`.
2. `items.reduce((sum, item) => sum + lineTotal(item), 0)` returns `12.75`.

### Further reading

- [Node.js documentation](https://nodejs.org/docs/latest/api/)
- [npm documentation](https://docs.npmjs.com/)
- [PDFKit getting started](https://pdfkit.org/docs/getting_started.html)
