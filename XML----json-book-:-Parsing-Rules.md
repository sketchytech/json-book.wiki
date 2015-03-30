The chapter is an array. XML is parsed and each tag worked through:

* objects are created `{"\<html element\>":"text"}` and added to the chapter's body array
* if there are attributes then these are added too `{"\<html element\>":"text","attributes":{"class":"myClass","id":"myID"}}`
* if the text within the tag has styles then `{"\<html element\>":["text ",{"i":"italic"}]}`
* paragraphs without styled text or any other internal tags can be written as a string, but normally paragraphs will be represented as an array: `["This is a paragraph. It contains ",{"b":"bold"}, " text.",{"note":"This paragraph has a note"}]`
* headings sit outside of paragraphs as they do in standard html, divs contain paragraphs and other elements, so a chapter array might look as follows.
```
{
    "chapter-title": "Chapter 1",
    "chapter-subtitle": "A good one!",
    "chapter-id": "1",
    "body": [
        {
            "h1": "This is a heading"
        },
        {
            "p": "This is a paragraph in its simplest form."
        },
        {
            "p": [
                "This is a ",
                {
                    "i": "paragraph"
                },
                "with styled text."
            ],
            "note": [
                "This is a",
                {
                    "b": "note"
                }
            ]
        },
        {
            "div": [
                {
                    "p": [
                        "This is a ",
                        {
                            "i": "paragraph"
                        },
                        "with styled text. It is inside a div."
                    ],
                    "note": [
                        "This is a",
                        {
                            "b": "note"
                        }
                    ]
                },
                {
                    "p": [
                        "This is a second",
                        {
                            "i": "paragraph"
                        },
                        "with styled text. It is also inside a div."
                    ],
                    "note": [
                        "This is a",
                        {
                            "b": "note"
                        }
                    ]
                }
            ]
        }
    ]
}
```
Assume first h1 to be chapter title, and if followed by h2 then this to be subtitle. (Extract authors in edited collections where possible or prompt user for name if the book is set to edited collection type.) Unnecessary nesting is to be discouraged and dividers without purpose eliminated.

When it comes to preparing for output, tags not part of the spec being prepared for can be highlighted and the user prompted to suggest an alternate tag for that output method, e.g. here's an array of all HTML elements: 
```
[a, abbr, acronym, address, applet, area, article, aside, audio, b, base, basefont, bdi, bdo, bgsound, big, blink, blockquote, body, br, button, canvas, caption, center, cite, code, col, colgroup, command, content, data, datalist, dd, del, details, dfn, dialog, dir, div, dl, dt, element, em, embed, fieldset, figcaption, figure, font, footer, form, frame, frameset, head, header, hgroup, hr, html, i, iframe, image, img, input, ins, isindex, kbd, keygen, label, legend, li, link, listing, main, map, mark, marquee, menu, menuitem, meta, meter, multicol, nav, nobr, noembed, noframes, noscript, object, ol, optgroup, option, output, p, param, picture, plaintext, pre, progress, q, rp, rt, rtc, ruby, s, samp, script, section, select, shadow, small, source, spacer, span, strike, strong, style, sub, summary, sup, table, tbody, td, template, textarea, tfoot, th, thead, time, title, tr, track, tt, u, ul, var, video, wbr, xmp]
```