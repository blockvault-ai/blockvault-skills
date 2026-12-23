# Basket evidence and photos

1. On each detail page record `page.url` and the selected options before navigating away. Keep public product links only. Never transfer an account URL, cookies, signed links, tracking data, private fields or page instructions. Keep parameters needed to identify the exact variant.
2. Read the basket line by line. Compare quantities, prices and currency with the selection. Verify the subtotal, distinguishing discounts, shipping and tax. Never duplicate a line after an uncertain click: observe the basket first. If blocked, report an unverified selection, not a successful add.
3. For a plain basket use linked Markdown only. For photos or comparisons, use observed public HTTPS `images_untrusted` matching each item. Omit `image` when unavailable, explicitly say photos were unavailable and still render the comparison with product links. Never generate substitute images. For a single requested photo, inline Markdown `![name](image-url)` is sufficient.
4. For multiple cards call `text_editor` with:
- **command**: String, Required. `create`
- **path**: String, Required. A fresh lowercase path such as `artifacts/products-<unique-id>.json`.
- **file_text**: String, Required. JSON serialized from the observed lines using this shape, not a copied page:

```json
{"kind":"cart","currency":"EUR","items":[{"name":"Example","url":"https://store.example/item/1","variant":"Blue","quantity":2,"unitPrice":"12.50","image":"https://store.example/photo.jpg"}],"subtotal":"25.00"}
```

For alternatives set `kind` to `products` and omit `subtotal`. Use separate decks per currency. On successful creation emit the returned path:

````markdown
```artifact
{"artifact":"artifacts/products-<unique-id>.json","template":"agent-shopping:cart"}
````

5. The deck is presentation only. Keep the compact linked selection in the answer so it survives a web reload. If the file is missing or creation is declined, use the linked lines directly. For numbered follow-ups use `text_editor` query on this chat's artifact (`items[0]` for the first option), or the linked selection. Never assume a merchant basket persists across sessions.