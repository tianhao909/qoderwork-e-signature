# 参考文档：电子签名 Skill API 与模式

## 文档解析

### .doc 文件（旧版 Word 格式）

使用 Node.js 的 `word-extractor`：

```javascript
const WordExtractor = require('word-extractor');
const extractor = new WordExtractor();
const doc = await extractor.extract('input.doc');

const body = doc.getBody();       // 全文内容
const headers = doc.getHeaders(); // 页眉
const footers = doc.getFooters(); // 页脚
```

### .docx 文件

**方法 A**：使用 docx skill 的提取工具（如可用则推荐）。

**方法 B**：直接解压读取 XML：

```bash
mkdir unpacked && unzip input.docx -d unpacked
# 主要内容：unpacked/word/document.xml
# 图片：unpacked/word/media/
```

### 签名位置检测

搜索以下关键词定位签名位置：

| 语言 | 关键词 |
|------|--------|
| 中文 | 签字、签名、承诺人签字、甲方签章、乙方签章 |
| 英文 | signature, sign here, signed by, authorized signature |

日期字段检测：`年.*月.*日`、`Date:`、`日期`

## 使用 docx-js 生成文档

### 完整文档结构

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
    children: [ /* 段落内容 */ ]
  }]
});

Packer.toBuffer(doc).then(buf => fs.writeFileSync("output.docx", buf));
```

### 插入签名图片

```javascript
new ImageRun({
  type: "png",            // 必须：指定图片类型
  data: fs.readFileSync("signature.png"),
  transformation: { width: 150, height: 70 },
  altText: {              // 三个字段都是必填
    title: "签名",
    description: "手写电子签名",
    name: "signature"
  }
})
```

**尺寸参考**：
- 宽度：120–200px（根据姓名长度调整）
- 高度：50–80px（根据图片宽高比调整）

### 常用字体

| 文档类型 | 字体 | 大小（半磅值） |
|----------|------|----------------|
| 中文正式文档 | SimSun（宋体） | 24（12pt） |
| 中文标题 | SimSun 加粗 | 36（18pt） |
| 中文字体签名 | STXingkai（华文行楷） | 画布上 72px |
| 英文正式文档 | Times New Roman | 24（12pt） |
| 英文字体签名 | Segoe Script | 画布上 48–72px |

### 中文引号转义

中文引号与 JS 字符串分隔符冲突，使用以下方式：

```javascript
// 模板字面量
new TextRun({ text: `以下简称\u201C主合同\u201D` })

// Unicode 转义
new TextRun({ text: "以下简称\u201C主合同\u201D" })
```

## 字体签名生成

当用户选择字体签名而非手写时：

```javascript
const { createCanvas, registerFont } = require('canvas');

registerFont('/path/to/font.ttf', { family: 'FontName' });

const width = 400, height = 150;
const canvas = createCanvas(width, height);
const ctx = canvas.getContext('2d');
ctx.clearRect(0, 0, width, height);   // 透明背景
ctx.font = '72px FontName';
ctx.fillStyle = '#000000';
ctx.textAlign = 'center';
ctx.textBaseline = 'middle';
ctx.fillText('姓名', width / 2, height / 2);

fs.writeFileSync('signature.png', canvas.toBuffer('image/png'));
```

### 各平台书法字体

| 平台 | 中文 | 英文 |
|------|------|------|
| Windows | STXINGKA.TTF（华文行楷） | Segoe Script |
| macOS | STXingkai.ttc | Snell Roundhand |
| Linux | 需安装 fonts-arphic | Liberation Serif Italic |

## 依赖

| 包名 | 用途 | 安装命令 |
|------|------|----------|
| docx | 创建 .docx 文件 | `npm install docx` |
| word-extractor | 读取 .doc 文件 | `npm install word-extractor` |
| canvas | 生成字体签名 | `npm install canvas` |
