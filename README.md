# Readium Guided Navigation

Guided navigation offers an alternative reading experience through a sequence of media fragments. In some cases, multiple media fragments are meant to be presented in parallel.

This document defines a syntax for Guided Navigation Documents, serialized in JSON and meant to be referenced in a [Readium Web Publication Manifest](https://readium.org/webpub-manifest).

**Editors:**

* Hadrien Gardeur

**Participate:**

* [GitHub](https://github.com/readium/guided-navigation/)
* [Discussions](https://github.com/readium/guided-navigation/discussions/)

## Use cases

* Synchronizing text with pre-recorded audio, for example in order to support [Media Overlays](https://www.w3.org/TR/epub/#sec-media-overlays) in EPUB, [DAISY publications](https://daisy.org/activities/standards/daisy/) or to distribute accessible audiobooks using the [Audiobook Profile](https://readium.org/webpub-manifest/profiles/audiobook) of RWPM.
* Extracting a Guided Navigation Document from an HTML/XHTML resource for a read aloud feature or a reader mode.
* Panel by panel navigation in comics/manga to facilitate reading on smaller screens.
* Providing a textual transcript and/or image descriptions for highly illustrated publications such as [Divina](https://readium.org/webpub-manifest/profiles/divina).

## 1. Guided Navigation Document

A Guided Navigation Document <strong class="rfc">must</strong> be identified using the following media type: `application/guided-navigation+json`.

### 1.1. `guided` property

| Name | Description | Format | Required? |
| ---- | ----------- | ------ | ---------- |
| `guided` | A sequence of resources and/or media fragments into these resources, meant to be presented sequentially to the user. | An array of [Guided Navigation Objects](#12-guided-navigation-object) | Yes |


### 1.2. Guided Navigation Object

Each Guided Navigation Object <strong class="rfc">must</strong> either contain:

- a `children` object containing at least one Guided Navigation Object
- or one or more of the following properties: `audioref`, `imgref`, `text`, `textref` or `videoref`

Guided Navigations Objects <strong class="rfc">should</strong> include one or more values for `role`.


| Name | Description | Format |
| ---- | ----------- | ------ |
| `audioref` | References an audio resource or a fragment of it. | URI reference |
| `children` | Items that are children of the containing Guided Navigation Object. | Guided Navigation Objects |
| `description`  | Accessible description, as defined by [Accessible Name and Description Computation 1.2](https://www.w3.org/TR/accname-1.2/). | String |
| `imgref` | References an image or a fragment of it. | URI reference |
| `name`  | Accessible name, as defined by [Accessible Name and Description Computation 1.2](https://www.w3.org/TR/accname-1.2/). | String |
| `text`  | Textual equivalent of the resources or fragment of the resources referenced by the current Guided Navigation Object. | String or Text Object |
| `textref`  | References a textual resource or a fragment of it. | URI reference |
| `videoref`  | References a video resource or a fragment of it. | URI reference |
| `role`     | Convey the structural semantics of a publication | Array of [roles](#3-roles) |

## 2. Relationship to the Readium Web Publication Manifest

Guided Navigation Documents are primarily designed to be referenced from a [Readium Web Publication Manifest](https://readium.org/webpub-manifest), in order to enable use cases that such manifests cannot handle on their own.

For example, a publication using the [EPUB profile](https://readium.org/webpub-manifest/profiles/epub) could handle [Media Overlays](https://www.w3.org/TR/epub-33/#sec-media-overlays) by parsing [SMIL files](https://www.w3.org/TR/SMIL3/) contained in the EPUB package and exposing them as Guided Navigation Documents.

### 2.1. Metadata requirements

If a publication references any Guided Navigation Document using `audioref`:

- it <strong class="rfc">must</strong> include a [`duration`](https://readium.org/webpub-manifest/contexts/default/#duration-and-number-of-pages) with the total duration for all audio resources referenced
- and it <strong class="rfc">should</strong> include one or more `narrator`

Publications that conform to the [EPUB profile](https://readium.org/webpub-manifest/profiles/epub) and map [SMIL](https://www.w3.org/TR/SMIL3/) to Guided Navigations Documents, <strong class="rfc">may</strong> also include a [`mediaOverlay`](https://readium.org/webpub-manifest/profiles/epub#mediaoverlay) property.

### 2.2. Discovering a Guided Navigation Document

Users <strong class="rfc">must</strong> be free to move in and out of a Guided Navigation experience at will. 

To do so, all resources in the `readingOrder` <strong class="rfc">must</strong> also point to the Guided Navigation Document that references them using the `alternate` property.

If this Guided Navigation Document contains any `audioref` element, then the Link Object <strong class="rfc">should</strong> also indicate the total duration for all `audioref` properties using `duration`.

*Example 2: An image in a Divina that links to a Guided Navigation Document as an alternative*

```json
"readingOrder": [
  {
    "href": "page1.jpg",
    "type": "image/jpeg",
    "alternate": [
      {
        "href": "guided.json",
        "type": "application/guided-navigation+json"
      }
    ]
  }
]
```

## 3. Roles

Roles are inherited from multiple specifications such as [HTML](https://html.spec.whatwg.org/), [ARIA](https://www.w3.org/TR/wai-aria-1.1/), [DPUB ARIA](https://www.w3.org/TR/dpub-aria-1.1/) and [EPUB 3 Semantics Vocabulary](https://www.w3.org/TR/epub-ssv-11/), in order to convey the structural semantics of a publication.

The full list of supported roles is available at: <https://readium.org/guided-navigation/roles>

Roles that are not registered in this list <strong class="rfc">must</strong> use a URI. Reading applications <strong class="rfc">must</strong> ignore roles they do not understand.

*Example 3: A Guided Navigation Object using a role that is not registered*

```json
{
  "textref": "chapter1.html#recipe",
  "role": ["section", "https://example.com/guided/recipe"]
}
```

Roles <strong class="rfc">should</strong> be used by reading applications to implement skippability (based on user preferences, some items could be skipped) and escapability (allowing users to escape from the current context, for example escaping from the content of a table to go back to the main text).

## 4. Media Fragments

`audioref`, `imgref`, `textref` and `videoref` are URI references, which may include a fragment identifier. As for [fragments in Readium Locators](https://readium.org/architecture/models/locators/#fragments), these fragments are media-specific.

### 4.1. Audio and video

Temporal fragments follow the [temporal dimension](https://www.w3.org/TR/media-frags/#naming-time) syntax of [Media Fragments URI 1.0](https://www.w3.org/TR/media-frags/).

| Syntax | Description | Example |
| ------ | ----------- | ------- |
| `t=start,end` | From `start` to `end`. | `chapter1.mp3#t=20,28` |
| `t=start` | From `start` to the end of the resource. | `chapter1.mp3#t=20` |
| `t=,end` | From the beginning of the resource to `end`. | `chapter1.mp3#t=,28` |

*Example 4: Audio fragments*

```json
{
  "guided": [
    {
      "audioref": "chapter1.mp3#t=,20",
      "role": ["paragraph"]
    },
    {
      "audioref": "chapter1.mp3#t=20,28",
      "role": ["paragraph"]
    },
    {
      "audioref": "chapter1.mp3#t=28",
      "role": ["paragraph"]
    }
  ]
}
```

### 4.2. Images

Spatial fragments follow the [spatial dimension](https://www.w3.org/TR/media-frags/#naming-space) syntax of [Media Fragments URI 1.0](https://www.w3.org/TR/media-frags/).

| Syntax | Description | Example |
| ------ | ----------- | ------- |
| `xywh=percent:x,y,w,h` | A rectangle in percentages of the image's width and height. | `page1.jpg#xywh=percent:10,10,20,20` |
| `xywh=x,y,w,h` | A rectangle in pixels. | `page1.jpg#xywh=160,120,320,240` |

*Example 5: Image fragments*

```json
{
  "guided": [
    {
      "imgref": "page1.jpg#xywh=percent:0,0,100,40",
      "role": ["panel"]
    },
    {
      "imgref": "page1.jpg#xywh=0,480,800,720",
      "role": ["panel"]
    }
  ]
}
```

### 4.3. Text

For HTML and XHTML resources, `textref` can use the following fragments, on their own or combined:

| Syntax | Description | Specification |
| ------ | ----------- | ------------- |
| `#identifier` | The element whose `id` is `identifier`. | [HTML](https://html.spec.whatwg.org/multipage/browsing-the-web.html#the-indicated-part-of-the-document) |
| `#css(selector)` | The element matched by a percent-encoded CSS Selector. | [`cssSelector`](https://readium.org/architecture/models/locators/extensions/html.html) |
| `#domrange(json)` | A range of text, as a percent-encoded JSON `domRange` Object. | [`domRange` Object](https://readium.org/architecture/models/locators/extensions/html.html#the-domrange-object) |
| `#:~:text=directive` | A range of text matched by a text directive. | [URL Fragment Text Directives](https://wicg.github.io/scroll-to-text-fragment/) |

`#css()` selectors relying on the position of an element, as well as `#domrange()` fragments, are only accurate against the resource as it was when they were generated.

*Example 6: Text fragments*

```json
{
  "guided": [
    {
      "textref": "chapter1.html#par1",
      "role": ["paragraph"]
    },
    {
      "textref": "chapter1.html#domrange(%7B%22start%22%3A%7B%22cssSelector%22%3A%22%23par2%22%2C%22textNodeIndex%22%3A0%2C%22charOffset%22%3A18%7D%2C%22end%22%3A%7B%22cssSelector%22%3A%22%23par2%22%2C%22textNodeIndex%22%3A2%2C%22charOffset%22%3A41%7D%7D)",
      "role": ["paragraph"]
    },
    {
      "textref": "chapter1.html#css(section.chapter%20%3E%20p%3Anth-child(3))",
      "role": ["paragraph"]
    },
    {
      "textref": "chapter1.html#:~:text=It%20is%20a%20truth,want%20of%20a%20wife",
      "role": ["paragraph"]
    }
  ]
}
```

## 5. Text

| Name | Description | Format |
| ---- | ----------- | ------ |
| `language` | Main language for the text, which can be locally overriden in the SSML representation. | BCP-47 language tag |
| `plain` | Contains a plain text representation of the text. | String |
| `ssml` | Contains an SSML representation of the text. | SSML |


*Example 7: Text representation with both plain text and SSML*

```json
{
    "imgref": "page10.jpg#xywh=percent:10,10,20,20",
    "text": {
      "plain": "The SSML standard is defined by the W3C.",
      "language": "en",
      "ssml": "The <say-as interpret-as=\"characters\">SSML</say-as> standard <break time=\"1s\"/>is defined by the <sub alias=\"World Wide Web Consortium\">W3C</sub>."
    }
}
```

## 6. Extensibility

Additional properties <strong class="rfc">may</strong> also be included in a Guided Navigation Object. Their names <strong class="rfc">must</strong> be URIs, including for extensions registered on this repository.

The following extensions are currently registered:

| Extension | Description |
| --------- | ----------- |
| [Table Extension](extensions/table.md) | `colspan` and `rowspan` for cells and headers spanning multiple columns or rows. |

*Example 8: A Guided Navigation Object using a property that is not registered*

```json
{
  "textref": "chapter1.html#par1",
  "role": ["paragraph"],
  "https://example.com/guided/readingLevel": 3
}
```

Reading applications <strong class="rfc">must</strong> ignore properties they do not understand.

## Appendix A - JSON Schema

The following JSON Schemas are available under version control: 

- Guided Navigation Document: <https://github.com/readium/guided-navigation/blob/master/schema/document.schema.json>

For the purpose of validating a Readium Guided Navigation Document, use the following JSON Schema resource: 

- <https://readium.org/guided-navigation/schema/document.schema.json>


## Appendix B - Examples

A few additional documents are available in order to illustrate how Guided Navigation can be leveraged for:

- [Accessible comics](examples/comics/)
- [Read aloud](examples/read-aloud/)

The following examples are also available to illustrate how other types of publication can be mapped to Guided Navigation:

*Example: Synchronizing text with pre-recorded audio*

```json
{
  "guided": [
    {
      "textref": "chapter1.html#start",
      "role": ["chapter"],
      "children": [
        {
          "textref": "chapter1.html#par1", 
          "audioref": "chapter1.mp3#t=0,20"
        },
        {
          "textref": "chapter1.html#par2", 
          "audioref": "chapter1.mp3#t=20,28"
        }
      ]
    }
  ]
}
```

*Example: Accessible audiobook using text fragments*

```json
{
  "guided": [
    {
      "audioref": "chapter1.mp3#t=0,20",
      "textref": "chapter1.html#:~:text=It%20is%20a%20truth,want%20of%20a%20wife"
    },
    { 
      "audioref": "chapter1.mp3#t=20,48",
      "textref": "chapter1.html#:~:text=However%20little%20known,of%20their%20daughters"
    }
  ]
}
```

*Example: Accessible audiobook using embedded text*

```json
{
  "guided": [
    {
      "audioref": "chapter1.mp3#t=0,7",
      "text": "This is the first sentence in this audiobook."
    },
    { 
      "audioref": "chapter1.mp3#t=7,16",
      "text": "Which is followed by a second, slightly longer sentence."
    }
  ]
}
```
