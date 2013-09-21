The easiest method for replicating web interface of a json-book parser would be to use a UIWebView within iOS to display the text and communicate through JavaScript. The alternative is to employ the use of Core Text and frame setting. Here are a list of links and classes to assist in the development of a 'core' level app that will be able to take advantage of more advanced typesetting:

[CTFramesetter Reference](https://developer.apple.com/library/ios/documentation/Carbon/Reference/CTFramesetterRef/Reference/reference.html#//apple_ref/c/func/CTFramesetterSuggestFrameSizeWithConstraints) - create each paragraph within its own text frame so that paragraphs can have notes/references/comments open beneath them in same way as jQuery web approach

[Text, Web, and Editing Programming Guide for iOS](https://developer.apple.com/library/ios/documentation/StringsTextFonts/Conceptual/TextAndWebiPhoneOS/CustomTextProcessing/CustomTextProcessing.html) - describes hit testing, word completion, etc.

[StackOverflow Resizing UITextView] (http://stackoverflow.com/questions/728704/resizing-uitextview)

[CTFontDescriptor Reference] (https://developer.apple.com/library/ios/documentation/Carbon/Reference/CTFontDescriptorRef/Reference/reference.html#//apple_ref/c/tdef/CTFontDescriptorRef) - link to hit testing? 

[Core Text Tutorial for iOS: Making a Magazine App - Marin Todorov] (http://www.raywenderlich.com/4147/core-text-tutorial-for-ios-making-a-magazine-app)

[Laying out text with CoreText - Cocoaphony] (http://robnapier.net/blog/laying-out-text-with-coretext-547)

### Connectivity and downloading json-book files from the Internet

[Apple's Reachability example code - detect Internet connection] (https://developer.apple.com/library/ios/samplecode/Reachability/Introduction/Intro.html#//apple_ref/doc/uid/DTS40007324-Intro-DontLinkElementID_2)