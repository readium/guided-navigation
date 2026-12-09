# Table Extension

This extension defines additional properties for Guided Navigation Objects that are part of a `table`.

## Properties

| Name | Description | Format |
| ---- | ----------- | ------ |
| `https://readium.org/guided-navigation/extensions/table#colspan` | Number of columns spanned by a `cell`, `columnheader` or `rowheader`, mirroring HTML's [`colspan`](https://html.spec.whatwg.org/multipage/tables.html#attr-tdth-colspan) attribute. Defaults to 1. | Integer (≥ 1) |
| `https://readium.org/guided-navigation/extensions/table#rowspan` | Number of rows spanned by a `cell`, `columnheader` or `rowheader`, mirroring HTML's [`rowspan`](https://html.spec.whatwg.org/multipage/tables.html#attr-tdth-rowspan) attribute. Defaults to 1. | Integer (≥ 1) |

These properties <strong class="rfc">must not</strong> be present on a Guided Navigation Object whose `role` does not include `cell`, `columnheader` or `rowheader`.

*Example: A footer cell spanning three columns*

```json
{
  "role": ["row"],
  "children": [
    {
      "role": ["cell"],
      "https://readium.org/guided-navigation/extensions/table#colspan": 3,
      "text": "No stock movement reported for Produce this week."
    }
  ]
}
```

## JSON Schema

- <https://readium.org/guided-navigation/schema/extensions/table.schema.json>
