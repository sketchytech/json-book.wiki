First attempt at defining a JSON file for describing the contents of an EPUB so that the json-book can be transformed into an EPUB of different types: one general EPUB, one formatted to iBooks specifications and one for Kindle conversion.

The app should know as little as possible about the export formats and be able to construct as many forms of output current and future as possible.
```
{
    "platform": "epub",
    "sub-platform": "iBooks",
    "subdirectories": [
        "META-INF",
        "OEBPS",
        "OEBPS/css",
        "OEBPS/images"
    ],
    "files":["mimetype"],
    "OEBPS/images": {"$0":"image-files"},
    "META-INF": {"files":["container.xml"],
        "container.xml": "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?><container version=\"1.0\" xmlns=\"urn:oasis:names:tc:opendocument:xmlns:container\"><rootfiles><rootfile full-path=\"OEBPS/content.opf\" media-type=\"application/oebps-package+xml\" /></rootfiles></container>"
    },
    "mimetype": "application/epub+zipheader",
    "OEBPS": {"files":["toc.xmhtl","content.opf"],"file-constructor":["chapter"],
        "chapter": [
            {
                "file-type": "xhtml",
                "header": [
                    "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"no\"?><!DOCTYPE html><html xmlns=\"http://www.w3.org/1999/xhtml\" xmlns:epub=\"http://www.idpf.org/2007/ops\"><head><title>",
                    {
                        "$0": "title"
                    },
                    "</title><link href=\"css/stylesheet.css\" rel=\"stylesheet\" type=\"text/css\" /></head><body id=\"",
                    {
                        "$0": "chapter-id"
                    },
                    "\" lang=\"",
                    {
                        "$0": "language-code",
                        "default": "en-US"
                    },
                    "\" xml:lang=\"",
                    {
                        "$0": "language-code",
                        "default": "en-US"
                    },
                    "\">"
                ],
                "body": {
                    "title": [
                        "<h1 class=\"title\">",
                        {
                            "$0": "title"
                        },
                        "</h1>"
                    ],
                    "subtitle": [
                        "<h2 class=\"subtitle\">",
                        {
                            "$0": "subtitle"
                        },
                        "</h2>"
                    ],
                    "paragraph": [
                        "<p class=\"",
                        {
                            "$0": "style",
                            "default": "none"
                        },
                        "\">",
                        {
                            "$0": "paragraph"
                        },
                        "</p>"
                    ],
                    "blockquote": [
                        "<blockquote>",
                        {
                            "$0": "blockquote"
                        },
                        "</blockquote>"
                    ],
                    "figure": [
                        "<figure><img src=\"",
                        {
                            "$0": "image-filename"
                        },
                        "\", alt=\"",
                        {
                            "$0": "image-description"
                        },
                        "\"",
                        "/><figcaption><p>",
                        {
                            "$0": "figure-caption"
                        },
                        "</p></figcaption></figure>"
                    ],
                    "italic": [
                        "<i>",
                        {
                            "$0": "italic-text"
                        },
                        "</i>"
                    ],
                    "bold": [
                        "<b>",
                        {
                            "$0": "bold-text"
                        },
                        "</b>"
                    ],
                    "link": [
                        "<a href=\"",
                        {
                            "$0": "link-url"
                        },
                        "\" >",
                        {
                            "$0": "link-text"
                        },
                        "</a>"
                    ],
                    "noteref": [
                        "<sup><a id=\"ref",
                        {
                            "$0": "note-number"
                        },
                        "\" epub:type=\"noteref\" href=\"#note",
                        {
                            "$0": "note-number"
                        },
                        "\">",
                        {
                            "$0": "note-number"
                        },
                        "</a></sup>"
                    ],
                    "note": [
                        "<aside id=\"note\" epub:type=\"footnote\">",
                        {
                            "$0": "note"
                        },
                        "</aside>"
                    ],
                    "reference": [
                        "<p class=\"ref\">",
                        {
                            "$0": "reference"
                        },
                        "</p>"
                    ]
                },
                "footer": "</body></html>"
            }
        ],
        "toc.xhtml": {
            "file-type": "xhtml",
            "header": "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"no\"?><html xmlns=\"http://www.w3.org/1999/xhtml\" xmlns:epub=\"http://www.idpf.org/2007/ops\"><head><title>Writing Creative Non-Fiction</title></head><body><nav id=\"toc\" epub:type=\"toc\"><h2>Contents</h2><ol>",
            "body": {
                "chapter": [
                    "<li><a href=\"",
                    {
                        "$0": "filename"
                    },
                    "\">",
                    {
                        "$0": "chapter-title"
                    },
                    "</a></li>"
                ]
            },
            "footer": [
                "</ol></nav><nav epub:type=\"landmarks\"><h2>Landmarks</h2><ol><li><a epub:type=\"cover\" href=\"cover.xhtml\">Cover</a></li><li><a epub:type=\"toc\" href=\"contents.xhtml\">Table of Contents</a></li><li><a epub:type=\"index\" href=\"index_creative_non_fiction.xhtml\">Index</a></li></ol></nav></body></html>"
            ]
        },
        "content.opf": {
            "file-type": "opf",
            "formatting": "plain-text",
            "header": "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?><package version=\"3.0\" xmlns=\"http://www.idpf.org/2007/opf\" unique-identifier=\"bookid\">",
            "body": [
                {
                    "section": "metadata",
                    "required-content": [
                        "header",
                        "title",
                        "author",
                        "language",
                        "//TODO: TO BE COMPLETED. Every required entry to have a default(?)"
                    ],
                    "header": "<metadata xmlns:dc=\"http://purl.org/dc/elements/1.1/\"><meta name=\"generator\" content=\"json-book\" /><meta name=\"cover\" content=\"images/cover.jpg\" />",
                    "title": [
                        "<dc:title>",
                        {
                            "$0": "book-title"
                        },
                        "</dc:title>"
                    ],
                    "author": [
                        "<dc:creator>",
                        {
                            "$0": "author-name"
                        },
                        "</dc:creator>"
                    ],
                    "subject": [
                        "<dc:subject>",
                        {
                            "$0": "subject"
                        },
                        "</dc:subject>"
                    ],
                    "description": [
                        "<dc:description>",
                        {
                            "$0": "description"
                        },
                        "</dc:description>"
                    ],
                    "publisher": [
                        "<dc:publisher>",
                        {
                            "$0": "publisher"
                        },
                        "</dc:publisher>"
                    ],
                    "date": [
                        "<dc:date>",
                        {
                            "$0": "date",
                            "format": "YYYY-MM-DD"
                        },
                        "</dc:date>"
                    ],
                    "rights": [
                        "<dc:rights>",
                        {
                            "$0": "rights",
                            "default": "Worldwide Exclusive"
                        },
                        "</dc:rights>"
                    ],
                    "language": [
                        "<dc:language>",
                        {
                            "$0": "language-code",
                            "default": "en-GB"
                        },
                        "</dc:language>"
                    ],
                    "modified": [
                        "<meta property=\"dcterms:modified\">",
                        {
                            "$0": "date",
                            "format": "YYYY-MM-DDTHH:MM:SSZ"
                        },
                        "</meta>"
                    ],
                    "footer": "</metadata>"
                },
                {
                    "section": "manifest",
                    "required": [
                        "coverpage"
                    ],
                    "header": "<manifest><item id=\"nav\" href=\"content.xhtml\" media-type=\"application/xhtml+xml\" properties=\"nav\" /><item id=\"stylesheet.css\" href=\"css/stylesheet.css\" media-type=\"text/css\" /><item id=\"cover\" href=\"image/cover.jpg\" media-type=\"image/jpeg\" properties=\"cover-image\" />",
                    "chapters": [
                        "\"item id=\"",
                        {
                            "$0": "chapter-id"
                        },
                        "\" href=\"",
                        {
                            "$0": "filename"
                        },
                        "\" media-type=\"application/xhtml+xml\" />"
                    ],
                    "images": [
                        "<item id=\"",
                        {
                            "$0": "image-id"
                        },
                        "\" href=\"image/",
                        {
                            "$0": "filename"
                        },
                        "\" media-type=\"image/",
                        {
                            "$0": "image-type",
                            "default": [
                                "jpeg",
                                "png"
                            ]
                        },
                        "\" />"
                    ],
                    "footer": "</manifest>"
                },
                {
                    "section": "spine",
                    "header": "<spine><itemref idref=\"coverpage\" /><itemref idref=\"title\" /><itemref idref=\"copyright\" /><itemref idref=\"nav\" />",
                    "chapters": [
                        "<itemref idref=\"",
                        {
                            "$0": "chapter-id"
                        },
                        "\" />"
                    ],
                    "footer": "</spine>"
                }
            ],
            "footer": "<guide><reference href=\"cover.xhtml\" title=\"Cover\" type=\"cover\" xmlns=\"http://www.idpf.org/2007/opf\" /><reference href=\"copyright.xhtml\" title=\"Copyright Page\" type=\"copyright-page\" /></guide></package>"
        }
    },
    "OEBPS/css": { "files":["stylesheet.css"],
        "stylesheet.css": {
            "rule-set": [
                {
                    "$0": "element"
                },
                ".",
                {
                    "$0": "style"
                },
                "{",
                {
                    "$0": "declaration-block"
                },
                "}"
            ],
            "file-type": "css"
        }
    }
}
```