# Read Aloud Examples

> This document is a work in progress meant to explore some of the common use cases that a read aloud implementation based on Guided Navigation will have to deal with.

## Sections and headers

### HTML

```html
<section role="doc-chapter" epub:type="chapter">
  <h1>Title of the chapter</h1>
</section>
```

### JSON

```json
{
  "role": ["section", "chapter"],
  "children": [
    {
      "role": ["heading1"],
      "text": "Title of the chapter"
    }
  ]
}
```

## Paragraphs

### HTML

```html
<p>It is a truth universally acknowledged, that a single man in possession of a good fortune, must be in want of a wife.</p>
```

### JSON

```json
{
  "role": ["paragraph"],
  "text": "It is a truth universally acknowledged, that a single man in possession of a good fortune, must be in want of a wife."
}
```

## Multilingual text

### HTML

```html
<p>This job requires a certain <em xml:lang="fr">savoir faire</em> that can only be acquired over time.</p>
```

### JSON

**Using SSML**

```json
{
  "role": ["paragraph"],
  "text": {
    "ssml": "This job requires a certain <lang xml:lang=\"fr\">savoir faire</lang> that can only be acquired over time.",
    "language": "en"
  }
}
```

**Using multiple text elements**

```json
{
  "role": ["paragraph"],
  "children": [
    {
      "text": {
        "plain": "This job requires a certain",
        "language": "en"
      }
    },
    {
      "text": {
        "plain": "savoir faire",
        "language": "fr"
      }
    },
    {
      "text": {
        "plain": "that can only be acquired over time.",
        "language": "en"
      }
    }
  ]
}
```

## Images

### HTML

```html
<img src="image1.avif" alt="Alternative text using the alt attribute">
<span role="img" aria-label="Rating: 4 out of 5 stars">
  <span>★</span>
  <span>★</span>
  <span>★</span>
  <span>★</span>
  <span>☆</span>
</span>
<figure aria-labelledby="cat-caption"> 
  <pre>
 /\_/\
( o.o )
   ^ 
  </pre>
 <figcaption id="cat-caption">
  ASCII Art of a cat face
 </figcaption>
</figure>
```

### JSON

```json
{
  "guided": [
    {
      "role": ["image"],
      "imgref": "image1.avif",
      "description": "Alternative text using the alt attribute"
    },
    {
      "role": ["image"],
      "description": "Rating: 4 out of 5 stars"
    },
    {
      "role": ["figure"],
      "description": "ASCII Art of a cat face"
    }
  ]
}
```

## Pagebreaks

> This is an experimental approach based on templated text where `{pagebreak}` can be substituted by the reading system based on user preferences.

### HTML

```html
<span id="pg04" role="doc-pagebreak" epub:type="pagebreak" title="4"/>
<p>And the next pagebreak is in the middle <span id="pg05" role="doc-pagebreak" epub:type="pagebreak" title="4"/> of a sentence.</p>
```

### JSON

```json
{
  "guided": [
    {
      "role": ["pagebreak"],
      "text": "4"
    },
    {
      "role": ["paragraph"],
      "text": {
        "plain": "And the next pagebreak is in the middle  of a sentence.", 
        "ssml": "And the next pagebreak is in the middle <readium:pagebreak id=\"page5\" /> of a sentence.",
        "language": "en"
      },
      "children": [
        {
          "role": ["pagebreak"],
          "id": "page5",
          "text": "5"
        }
      ]
    }
  ]
}
```

### Read-aloud output

**User preference set to read pagebreaks at the end of the text**

* Pagebreak. Page: 4.
* And the next pagebreak is in the middle of a sentence.
* Pagebreak. Page: 5.

**User preference set to read pagebreaks in the middle of the text**

* Pagebreak. Page: 4.
* And the next pagebreak is in the middle (Pagebreak. Page: 5.) of a sentence.

**User preference set to skip pagebreaks**

* And the next pagebreak is in the middle of a sentence.

## Lists

### HTML

```html
<ul>
  <li>First item</li>
  <li>Second item</li>
  <li>Third item</li>
</ul>
```

### JSON

```json
{
  "role": ["list"],
  "children": [
    {
      "role": ["listItem"],
      "text": "First item"
    },
    {
      "role": ["listItem"],
      "text": "Second item"
    },
    {
      "role": ["listItem"],
      "text": "Third item"
    }
  ]
}
```

## Footnotes and endnotes

> This is an experimental approach based on templated text where `{noteref}` can be substituted by the reading system based on user preferences.

### HTML

```html
<p>This text has a footnote in the same resource <a href="#note1" epub:type="noteref" role="doc-noteref">[1]</a> and an endnote <a href="endnote.xhtml#note2" epub:type="noteref" role="doc-noteref">[2]</a>.</p>
<p>This is a paragraph without a footnote.</p>
<aside id="note1" epub:type="footnote" role="doc-footnote">Text of the footnote</aside>
```

### JSON

```json
{
  "guided": [
    {
      "role": ["paragraph"],
      "text": {
        "plain": "This text has a footnote in the same resource and an endnote.",
        "ssml": "This text has a footnote in the same resource <readium:noteref id=\"note1\" /> and an endnote <readium:noteref id=\"note2\" />.",
        "language": "en"
      },
      "children": [
        {
          "role": ["noteref"],
          "id": "note1",
          "text": "[1]",
          "children": [
            {
              "role": ["footnote", "aside"],
              "text": "Text of the footnote"
            }
          ]
        },
        {
          "role": ["noteref"],
          "id": "note2",
          "text": "[2]",
          "children": [
            {
              "textref": "endnote.xhtml#note2"
            }
          ]
        }
      ]
    },
    {
      "role": ["paragraph"],
      "text": "This is a paragraph without a footnote."
    }
  ]
}
```

### Read-aloud output

**User preference set to read notes at the end of the text**

* This text has a footnote in the same resource and an endnote.
* Start of the footnote. Text of the footnote. End of the footnote.
* Start of the endnote. Text of the endnote. End of the endnote.
* This is a paragraph without a footnote.

**User preference set to read notes in the middle of the text**

* This text has a footnote (Start of the footnote. Text of the footnote. End of the footnote.) in the same resource and an endnote (Start of the endnote. Text of the endnote. End of the endnote.).
* This is a paragraph without a footnote.

**User preference set to skip notes**

* This text has a footnote in the same resource and an endnote.
* This is a paragraph without a footnote.

## Tables

### HTML

```html
<table>
  <caption>Council budget (in £) 2018</caption>
  <thead>
    <tr>
      <th scope="col">Items</th>
      <th scope="col">Expenditure</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Donuts</th>
      <td>3,000</td>
    </tr>
    <tr>
      <th scope="row">Stationery</th>
      <td>18,000</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Totals</th>
      <td>21,000</td>
    </tr>
  </tfoot>
</table>
```

### JSON

```json
{
  "role": ["table"],
  "children": [
    {
      "role": ["tableHead"],
      "children": [
        { "role": ["row"], "children": [
          { "role": ["columnheader"], "text": "Items" },
          { "role": ["columnheader"], "text": "Expenditure" }
        ]}
      ]
    },
    {
      "role": ["tableBody"],
      "children": [
        { "role": ["row"], "children": [
          { "role": ["rowheader"], "text": "Donuts" },
          { "role": ["cell"], "text": "3,000" }
        ]},
        { "role": ["row"], "children": [
          { "role": ["rowheader"], "text": "Stationery" },
          { "role": ["cell"], "text": "18,000" }
        ]}
      ]
    },
    {
      "role": ["tableFooter"],
      "children": [
        { "role": ["row"], "children": [
          { "role": ["rowheader"], "text": "Totals" },
          { "role": ["cell"], "text": "21,000" }
        ]}
      ]
    }
  ]
}
```

### Read-aloud output

* Table with 2 columns and 4 rows.
* Items: Donuts. Expenditure: 3,000.
* Items: Stationery. Expenditure: 18,000.
* Footer: Totals. 21,000.
* End of table.

## Table cell spans

### HTML

```html
<table>
  <caption>Weekly stock check</caption>
  <thead>
    <tr>
      <th scope="col">Category</th>
      <th scope="col">Item</th>
      <th scope="col">Quantity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" rowspan="2">Bakery</th>
      <td>Donuts</td>
      <td>12</td>
    </tr>
    <tr>
      <td>Bagels</td>
      <td>8</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="3">No stock movement reported for Produce this week.</td>
    </tr>
  </tfoot>
</table>
```

### JSON

```json
{
  "role": ["table"],
  "children": [
    {
      "role": ["tableHead"],
      "children": [
        { "role": ["row"], "children": [
          { "role": ["columnheader"], "text": "Category" },
          { "role": ["columnheader"], "text": "Item" },
          { "role": ["columnheader"], "text": "Quantity" }
        ]}
      ]
    },
    {
      "role": ["tableBody"],
      "children": [
        { "role": ["row"], "children": [
          { "role": ["rowheader"], "https://readium.org/guided-navigation/extensions/table#rowspan": 2, "text": "Bakery" },
          { "role": ["cell"], "text": "Donuts" },
          { "role": ["cell"], "text": "12" }
        ]},
        { "role": ["row"], "children": [
          { "role": ["cell"], "text": "Bagels" },
          { "role": ["cell"], "text": "8" }
        ]}
      ]
    },
    {
      "role": ["tableFooter"],
      "children": [
        { "role": ["row"], "children": [
          { "role": ["cell"], "https://readium.org/guided-navigation/extensions/table#colspan": 3, "text": "No stock movement reported for Produce this week." }
        ]}
      ]
    }
  ]
}
```

### Read-aloud output

* Table with 3 columns and 4 rows.
* Category: Bakery. Item: Donuts. Quantity: 12.
* Category: Bakery. Item: Bagels. Quantity: 8.
* Footer: No stock movement reported for Produce this week.
* End of table.
