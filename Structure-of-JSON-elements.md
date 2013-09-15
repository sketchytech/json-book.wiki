A book is an array of chapters, a chapter is an object with an array of paragraphs, headings, notes, references, images, and so on. A paragraph can be either a single string within the chapter's array"
 
```
"This is a paragraph in its simplest form."
```

or it can be an array of strings and objects:

```
[
    "This is a ",
    {
        "i": "paragraph"
    },
    "with a styled element."
]
```

A note is an object in the same way as styled text - there is no list of notes:

```
{
    "note": "This is a note"
}
```

This is a note with styled text:

```
{
    "note": [
        "This is a note ",
        {
            "i": "with styled text"
        }
    ]
}
```

A heading is an object outside the paragraph:

```
{
    "h1":"This is a heading"
}
```

These fit together in a chapter like this

```
{
    "Chapter 1": [
        {
            "h1": "This is a heading"
        },
        [
            "This is a paragraph in its simplest form.",
            [
                "This is a ",
                {
                    "i": "paragraph"
                },
                "with a styled element."
            ],
            {
                "note": [
                    "This is a",
                    {
                        "b": "note"
                    }
                ]
            }
        ]
    ]
}
```

Links and citations need a bit more information.

Links are written:

```
{
    "a": [
        "display text",
        "URL"
    ]
}
```

If the display text contains styled text, simply use an array:

```
{
    "a": [
        [
            {
                "i": "display"
            },
            " text"
        ],
        "URL"
    ]
}
```

Citations are more specific and look like this:

```
{
    "citation": [
        "surname",
        "first names or initials",
        "date",
        "page numbers"
    ]
}
```

And they will be paired with a reference list where entries can be written with a chosen level of richness and complexity based on needs. While a reference could simply be a string, the simplest useful reference structure  is:

```
[
    "surname",
    "first names or initials",
    "date",
    "edited",
    "reference text",
    "link",
    "DOI"
]
```

The edited string can be edited, author or empty, or non-existent. The parser will search the array for a match to edited and if found will include (ed.) or (eds) in reference list.

Where multiple authors exist an array with an even number of entries is required to pair surname and forenames.

```
[
    [
        "author1 surname",
        "author1 forenames",
        "author2 surname",
        "author2 forenames"
    ],
    "date",
    "authored",
    "reference text",
    "link",
    "DOI"
]
```

It could be made more complex if access to a high level of meta-data was necessary:

```
[
    [
        "author1 surname",
        "author1 forenames",
        "author2 surname",
        "author2 forenames"
    ],
    "chapter title",
    "chapter subtitle",
    {
        "book": [
            [
                "editor1 surname",
                "editor1 forenames",
                "editor2 surname",
                "editor2 forenames"
            ],
            "title",
            "subtitle",
            "city",
            "publisher",
            "ISBN"
        ]
    },
    "page numbers",
    "linking URL",
    "DOI"
]
```

All of this relies on a structured logic whereby if elements are not required they are given as an empty string. The former simple structure is the preferred approach but the latter can be employed or adapted for more demanding work.

The reference list can be placed anywhere within the chapter array (or book array if preferred) and is an object containing an array:

```
{
    "references": [
        [
            "surname",
            "first names or initials",
            "date",
            "reference text",
            "link",
            "DOI"
        ],
        [
            [
                "author1 surname",
                "author1 forenames",
                "author2 surname",
                "author2 forenames"
            ],
            "date",
            "reference text",
            "link",
            "DOI"
        ]
    ]
}
```

Typically the order that references are arranged within the array is the order in which they'll appear in any reference list, but if required an automated sort could be performed by the parser, removing the necessity for the editor to place in alpha or date order and for the reference list to be reorganized dynamically by author or date, or even in more complex scenarios by type (e.g. journal article, edited book, etc.).

Metadata. Metadata is simply an object inserted within the book object array:
```
{
    "metadata": {
        "author": "Jim Smith",
        "imprint": "self"
    }
}
```
**At present this is metadata example is greatly simplified and will be expanded. An example for linking images will also be provided in the near future.**

[For index structure click here.](https://github.com/sketchytech/json-book/wiki/Structure-of-JSON-elements----Index)