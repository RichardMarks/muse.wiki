# Markdown Tips

### Page breaks

Markdown does not have a native feature to insert a page break into your page, which is essential when processing to PDF.

But you can include HTML and when converting from Markdown to PDF using Puppeteer, it will render appropriately.

```html
<div style="page-break-after: always"></div>
```
