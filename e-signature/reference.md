# Reference: E-Signature Skill API & Patterns

## Document Parsing

### .doc Files (Legacy Word Format)

Use `word-extractor` for Node.js:

```javascript
const WordExtractor = require('word-extractor');
const extractor = new WordExtractor();
const doc = await extractor.extract('input.doc');

const body = doc.getBody();       // Full text content
const headers = doc.getHeaders(); // Header text
const footers = doc.getFooters(); // Footer text
```

### .docx Files

**Option A**: Use the `docx` skill's extraction tools (recommended if available).

**Option B**: Unzip and read XML directly:

```bash
mkdir unpacked && unzip input.docx -d unpacked
# Main content: unpacked/word/document.xml
# Images: unpacked/word/media/
```

### Signature Field Detection

Search for these keywords to locate signature positions:

| Language | Keywords |
|----------|----------|
| Chinese  | 签字、签名、承诺人签字、甲方签章、乙方签章 |
| English  | signature, sign here, signed by, authorized signature |

Also detect date fields: `年.*月.*日`, `Date:`, `日期`

## Document Generation with docx-js

### Full Document Structure

```javascript
const { Document, Packer, Paragraph, TextRun, ImageRun,
        AlignmentType, Header, Footer, PageNumber } = require('docx');
const fs = require('fs');

const doc = new Document({
  styles: {
    default: { document: { run: { font: "SimSun", size: 24 } } }
  },
  sections: [{
    properties: {
      page: { margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 } }
    },
    children: [ /* paragraphs here */ ]
  }]
});

Packer.toBuffer(doc).then(buf => fs.writeFileSync("output.docx", buf));
```

### Inserting Signature Image

```javascript
new ImageRun({
  type: "png",            // REQUIRED: specify image type
  data: fs.readFileSync("signature.png"),
  transformation: { width: 150, height: 70 },
  altText: {              // All three fields required
    title: "Signature",
    description: "Handwritten electronic signature",
    name: "signature"
  }
})
```

**Sizing guide**: Typical signature image dimensions:
- Width: 120–200px (adjust based on name length)
- Height: 50–80px (adjust based on image aspect ratio)

### Common Font Choices

| Document Type | Font | Size (half-points) |
|---------------|------|---------------------|
| Chinese formal | SimSun (宋体) | 24 (12pt) |
| Chinese title | SimSun bold | 36 (18pt) |
| Chinese signature (font-based) | STXingkai (华文行楷) | 72px on canvas |
| English formal | Times New Roman | 24 (12pt) |
| English signature (font-based) | Segoe Script | 48–72px on canvas |

### Chinese Quotation Mark Escaping

Chinese smart quotes conflict with JS string delimiters. Use either:

```javascript
// Template literal
new TextRun({ text: `以下简称\u201C主合同\u201D` })

// Unicode escape
new TextRun({ text: "以下简称\u201C主合同\u201D" })
```

## Font-Based Signature Generation

When the user opts for a generated signature instead of handwriting:

```javascript
const { createCanvas, registerFont } = require('canvas');

// Register font
registerFont('/path/to/font.ttf', { family: 'FontName' });

const width = 400, height = 150;
const canvas = createCanvas(width, height);
const ctx = canvas.getContext('2d');
ctx.clearRect(0, 0, width, height);   // Transparent background
ctx.font = '72px FontName';
ctx.fillStyle = '#000000';
ctx.textAlign = 'center';
ctx.textBaseline = 'middle';
ctx.fillText('Name Here', width / 2, height / 2);

fs.writeFileSync('signature.png', canvas.toBuffer('image/png'));
```

### Common Calligraphic Fonts by Platform

| Platform | Chinese | English |
|----------|---------|---------|
| Windows  | STXINGKA.TTF (华文行楷) | Segoe Script |
| macOS    | STXingkai.ttc | Snell Roundhand |
| Linux    | Install via fonts-arphic | Liberation Serif Italic |

## Dependencies

| Package | Purpose | Install |
|---------|---------|---------|
| docx | Create .docx files | `npm install docx` |
| word-extractor | Read .doc files | `npm install word-extractor` |
| canvas | Generate font-based signatures | `npm install canvas` |
