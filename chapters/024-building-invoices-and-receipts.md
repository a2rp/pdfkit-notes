# 24. Building invoices and receipts

An invoice PDF combines customer information, item rows, totals, dates, and a payment note. Calculate money values from validated data before drawing. Do not trust a client-provided total; recompute it on the server. Store currency values using an appropriate decimal or integer-minor-unit representation in your application, then format for display.

```js
const items = [
  { description: 'Notebook', quantity: 2, unitPrice: 4.50 },
  { description: 'Pen', quantity: 3, unitPrice: 1.25 },
];
const total = items.reduce(
  (sum, item) => sum + item.quantity * item.unitPrice,
  0,
);
const money = new Intl.NumberFormat('en-US', {
  style: 'currency', currency: 'USD',
});
```

Draw each line item in a predictable row layout:

```js
let y = 220;
for (const item of items) {
  const lineTotal = item.quantity * item.unitPrice;
  doc.text(item.description, 50, y, { width: 230 });
  doc.text(String(item.quantity), 290, y, { width: 50, align: 'right' });
  doc.text(money.format(lineTotal), 360, y, { width: 120, align: 'right' });
  y += 24;
}
doc.font('Helvetica-Bold').text(`Total: ${money.format(total)}`, 360, y + 12, {
  width: 120, align: 'right',
});
```

Real invoices may need tax, discounts, locale-specific rules, legal identifiers, and page continuation. Define rounding rules and test boundary values. Add metadata and a clear invoice number; keep personal information to the minimum required.

## Practice

1. **Exercise:** Calculate the sample invoice total.
2. **Challenge:** Why should the server recalculate a total instead of trusting a browser field?

### Answers

1. `2 × 4.50 + 3 × 1.25 = 12.75`.
2. Browser input can be changed. Recalculating from validated line items protects business rules and prevents tampering.

### Further reading

- [PDFKit text layout](https://pdfkit.org/docs/text.html)
- [PDFKit tables](https://pdfkit.org/docs/table.html)
