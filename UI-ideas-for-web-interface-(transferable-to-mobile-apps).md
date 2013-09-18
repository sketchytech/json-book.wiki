When I read scrolling text, I generally scroll to the middle of the window the text I'm reading making the lower 50% a distraction. Of course we need some of that lower 50% to show what comes next, but when the text flows off the bottom of the window and beyond then it becomes too much and creates an urgency to move on and scroll through it all. It is therefore necessary to find an optimal amount of whitespace for the lower part of the window (and it seems to me this should be a percentage not a fixed amount).

Not only would this white-space area provide less distraction it could further work to orientate the reader through numbering/progress (like we have page numbers in a book). This would be subtle and provide a way to also bookmark (see notes below).

The white-space at the top is important for the opening of a chapter, as it is in a book, but the text flowing off the top isn't as distracting as that coming up from the bottom, so the reader might choose to tap and dismiss this top (semi-transparent) white-space. Although dismissing the top white-space won't dismiss the bottom one (and the bottom white-space should only ever need to be dismissed to display full-page images).  

### Restrict the area of text using top and bottom borders, to make it easier to focus and read scrolling text

![Screen with white borders top and bottom](http://developer.gylphi.co.uk/json-book/screenshots/screen1.jpg)

TODO: In top border shift 'Contents' text to left and 'Index' to right then replace search with a central magnifying glass icon above the two. Tapping the icon would expand a search box and results would appear above, the border sliding down to accommodate them.

### Hide top border with a tap

![Screen with top border tapped away](http://developer.gylphi.co.uk/json-book/screenshots/screen2.jpg)

Notes: Tapping outside a paragraph hides/shows the top border. The number at the bottom is a percentage or progress number to orientate the reader. Tapping it turns it red and stores a bookmark. Tapping to the left of the number takes you to the previous bookmark (and appropriate place in text) and tapping on the right takes you forward to the next one. Idea: a long press on the number could open a list of all bookmarks.

### Example of a paragraph note open in this view

![Screen with top border tapped away](http://developer.gylphi.co.uk/json-book/screenshots/screen3.jpg)

Note: For more examples of how notes and references can expand see [YouTube examples] (http://www.youtube.com/watch?v=bZXXf0TJCxI&feature=c4-overview&list=UUJRU6oODXwQyGyy9lvIZhmQ)

### Merging scrolling and paging

Look further at paging metaphorically and how the page and our expectations of the page can be leveraged.

Useful JavaScript links:

[onScreen jQuery plugin] (http://benpickles.github.io/onScreen/)

[Check if element is visible after scrolling - StackOverflow] (http://stackoverflow.com/questions/487073/check-if-element-is-visible-after-scrolling)

It could possibly be linked with flick up paging if someone were to prefer reading top to bottom rather than scrolling text to where their eyes are.