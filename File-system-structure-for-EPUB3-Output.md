```
{
    "platform": "epub",
    "version": 3,
    "subdirectories": [
        "META-INF",
        "OEBPS",
        "OEBPS/css",
        "OEBPS/images"
    ],
    "files": {
        "mimetype": "application/epub+zipheader",
        "encoding": "UTF-8"
    },
    "OEBPS/images": {
        "files": {
            "$0": "images"
        }
    },
    "META-INF": {
        "files": {
            "container.xml": "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?><container version=\"1.0\" xmlns=\"urn:oasis:names:tc:opendocument:xmlns:container\"><rootfiles><rootfile full-path=\"OEBPS/content.opf\" media-type=\"application/oebps-package+xml\" /></rootfiles></container>"
        },
        "encoding": "UTF-8"
    },
    "OEBPS": {
        "files": [
            {
                "toc.xmhtl": "$0"
            },
            {
                "content.opf": "$0"
            },
            {
                "$0": "chapters"
            }
        ],
        "encoding": "UTF-8"
    },
    "OEBPS/css": {
        "files": {
            "stylesheet.css": "$0"
        },
        "encoding": "UTF-8"
    }
}
```
Currently $0 used as a key indicates that the filename is dynamic (and that there will be multiple files), while its value is a json-book **keyword** indicating the type of content.

$0 used as a value indicates content with a static title where the content is dynamic.

Where key and values are both static strings then this content can be written immediately to the file.

Note: a global encoding value can be given, which can then be overridden inside individual file objects if necessary.