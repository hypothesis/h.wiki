This page discusses ways to allow linking to any webpage, such that (i) Hypothesis is already loaded, and (ii) the visible annotations are possibly filtered by the sender, focusing either on the annotations the sender made, on particular tags, etc.

The issue is similar to [Linking to an Annotation](https://github.com/hypothesis/h/wiki/Linking-to-an-annotation) in that both require loading the Hypothesis UI automatically, without requiring the receiver - who may know nothing about Hypothesis - to find and use the H bookmarklet. It is related to [Views and Sorts](https://github.com/hypothesis/h/wiki/Views-and-sorts) in that the sender of the link may want to focus on annotations by a certain user, with a certain tag, etc.

# URL Format
If there are few criteria for the 'view' (see [Views and Sorts](https://github.com/hypothesis/h/wiki/Views-and-sorts)), a full URL may provide the user with a URL that 'makes sense', e.g.:

hypothes.is/v/UserName/Tag1/Tag2/#imf.org/external/research/index.aspx

If there are too many parameters or the URL would otherwise be too long, or the user opted for a shorter URL, the 'View' information could be stored in the Hypothesis database, returning a shortened URL to the user, e.g.:

hypothes.is/v/Kj2d5S

By using the /v/ route, possible confusions with links to annotations - using the /a/ route - are avoided.

# Technical Implementation
The first approach is to embed the source website in an iframe, which it may or may not allow. This approach is used in the [mockup of source site in frame](http://jtremback.github.com/hypotheFrame/build-7881d1e/index.html).

The second approach is to process the source website's HTML - only the HTML, not the images or other resources - on the server, and insert a < script > tag that includes Hypothesis into the page, while adding a < base > tag to make sure all the resource links are still valid [see [this code](https://github.com/acorver/h/blob/develop/h/views.py#L34)].

A third option would be to try one of the above implementations, but implement a check for the existence of Hypothesis on the page, so that if websites already include H, they loaded as usual.