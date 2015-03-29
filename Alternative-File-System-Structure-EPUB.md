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
    "files": [
        {
            "mimetype": "application/epub+zipheader",
            "subdirectory": null
        },
        {
            "$0": "images",
            "subdirectory": "OEBPS/images"
        },
        {
            "container.xml": "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?><container version=\"1.0\" xmlns=\"urn:oasis:names:tc:opendocument:xmlns:container\"><rootfiles><rootfile full-path=\"OEBPS/content.opf\" media-type=\"application/oebps-package+xml\" /></rootfiles></container>",
            "subdirectory": "META-INF"
        },
        {
            "toc.xmhtl": "$0",
            "subdirectory": "OEBPS"
        },
        {
            "content.opf": "$0",
            "subdirectory": "OEBPS"
        },
        {
            "$0": "chapters",
            "subdirectory": "OEBPS"
        },
        {
            "stylesheet.css": "$0",
            "subdirectory": "OEBPS/css"
        }
    ]
}
```