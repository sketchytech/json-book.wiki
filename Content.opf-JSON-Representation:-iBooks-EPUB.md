```
{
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
}
```