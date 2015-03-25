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
    "citation": ["text",
    "reference": {
                 "surname":"Levings",
                 "forename":"Anthony",
                 "date":2015,
                 "title":"Great Book",
                 "subtitle":"The Best Book",
                 "publisher":"Gylphi",
                 "place":"Canterbury",
                 "DOI":"10.1002/0470841559", 
                 "id":"A178"
                  }]
}
```
Where there are a series of authors use an array of surnames and forenames. These arrays should be evenly balanced in number.

The full reference doesn't have to be given inline, the DOI (ISBN?) or some other id number can replace the reference and this will link to a reference at the end of the text:

```
{"references": [{
                 "surname":"Levings",
                 "forename":"Anthony",
                 "date":2015,
                 "title":"Great Book",
                 "subtitle":"The Best Book",
                 "publisher":"Gylphi",
                 "place":"Canterbury",
                 "DOI":"10.1002/0470841559", 
                 "id":"A178"
                  }]
}
```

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