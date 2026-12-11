# 30. Project: invoice generator

This project turns validated invoice data into a PDF. It demonstrates totals, reusable formatting, a line-item loop, output streams, and safe error handling. Install PDFKit as described in Chapter 3 and create `invoice.js`.

```js
const fs = require('node:fs');
const { PDFDocument } = require('pdfkit');

const invoice = {
  number: 'INV-1001',
  customer: 'Asha Rao',
  items: [
    { description: 'Notebook', quantity: 2, unitPrice: 4.50 },
    { description: 'Pen', quantity: 3, unitPrice: 1.25 },
  ],
};

function validateInvoice(data) {
  if (!data.number || !data.customer || !Array.isArray(data.items)) {
    throw new Error('Invoice number, customer, and items are required');
  }
  for (const item of data.items) {
    if (!item.description || !Number.isInteger(item.quantity) || item.quantity <= 0 || item.unitPrice < 0) {
      throw new Error('Each item needs a description, positive quantity, and non-negative price');
    }
  }
}

validateInvoice(invoice);
const total = invoice.items.reduce((sum, item) => sum + item.quantity * item.unitPrice, 0);
const money = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });
const doc = new PDFDocument({ margin: 50, info: { Title: `Invoice ${invoice.number}` } });
const output = fs.createWriteStream('invoice.pdf');
doc.on('error', (err) => console.error('PDF error:', err));
output.on('error', (err) => console.error('File error:', err));
output.on('finish', () => console.log('invoice.pdf created'));
doc.pipe(output);

doc.font('Helvetica-Bold').fontSize(24).text('INVOICE');
doc.font('Helvetica').fontSize(11).text(`Number: ${invoice.number}`);
doc.text(`Customer: ${invoice.customer}`);
doc.moveDown();
doc.font('Helvetica-Bold').text('Description                         Qty              Amount');
doc.moveDown(0.5);
for (const item of invoice.items) {
  const amount = item.quantity * item.unitPrice;
  doc.font('Helvetica').text(
    `${item.description}                       ${item.quantity}              ${money.format(amount)}`,
  );
}
doc.moveDown();
doc.font('Helvetica-Bold').text(`Total: ${money.format(total)}`, { align: 'right' });
doc.end();
```

The spacing above is intentionally simple; production layouts should use columns or a table so long descriptions align. The sample uses JavaScript numbers for clarity. For financial systems, define exact decimal rounding rules and represent currency in integer minor units or a decimal library to avoid floating-point surprises.

## Exercises and challenge

1. Add a third line item and confirm the total.
2. Reject an invoice with an empty items array if the business requires at least one item.
3. Challenge: add a tax row with a rate supplied by trusted configuration.

### Answers

1. Append an object to `items`; the `reduce()` calculation and output loop include it automatically.
2. Add `if (data.items.length === 0) throw new Error('At least one item is required');` inside validation.
3. Calculate a subtotal first, then `tax = subtotal * trustedRate`; format the tax and grand total. Define rounding behavior before using this for real billing.

### Further reading

- [PDFKit text](https://pdfkit.org/docs/text.html)
- [PDFKit tables](https://pdfkit.org/docs/table.html)
