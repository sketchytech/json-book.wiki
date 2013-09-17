### Merging scrolling and paging

Look at paging metaphorically, the text currently offscreen should start off semi-transparent (or grey) when the black text reaches the top of the page the black text should become transparent and the transparent text become black and then the cycle should start again.

To achieve this with JavaScript use page offset and these useful links:

[onScreen jQuery plugin] (http://benpickles.github.io/onScreen/)

[Check if element is visible after scrolling - StackOverflow] (http://stackoverflow.com/questions/487073/check-if-element-is-visible-after-scrolling)

It could possibly be linked with flick up paging if someone were to prefer reading top to bottom rather than scrolling text to where their eyes are.