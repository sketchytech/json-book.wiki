```
{
    "chapter": {
        "file-type": "xhtml",
        "platform": "epub",
        "subplatform": "iBooks",
        "version": 3,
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
}
```