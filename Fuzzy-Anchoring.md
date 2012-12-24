# Design notes for the Fuzzy Anchoring solution #

(This is a draft, not finalized in any way, it does not even contain all the bits that has already been discussed. Please don't use it in any way.)

## Task ##

Given a (stored) annotation, and a source document (e.g. a web page), decide
* the specific place (selection) in the source that the annotation originally was associated with
* exactly what, if anything, has changed between the annotation's anchor and the selection
* whether we should reattach the annotation at all

## Input ##

For each annotation, we will store:
* The original content of the source selection
* The (32-char long) prefix that was immediately before the selection
* The (32-char long) postfix that was immediately after the selection
* The original position of the start and end of the selection (both as xpath/offset, and as absolute character count (counted in display-cleaned content text)

## Proposed algorithm ##

The process of reattaching the anchor consists of three phases:

1.  **Scanning phase**: when the content of the document is available (and finalized), we analyze the whole document, and compute the mapping between the DOM elements, and absolute character positions. This needs to be done only once.
2. **Locating phase**: for each annotation, we do a _fuzzy-search_ (in the text of the current page) for the stored prefix and postfix. We try to locate where they went. We are starting at the stored location, and move from there. **Q1: When searching for the postfix, do we factor in where the prefix was found? How much variation of the prefix-postfix distance can we allow, when deciding whether to accept the postfix?** If the prefix and postfix was located, and the locations were accepted, then we move to the _verification phase._ **Q2: What happens if we can't find a satisfactory match here?  What happens if we find the prefix but not the postfix, or vice versa?**  
3. **Verification phase**: for each annotation, we take the current text between the located prefix and postfix, and compare it with the stored selection. If the Levenshtein distance is acceptable, we have our anchor. When showing the quote, we can show a visual diff, computed from the stored selection and what was found. **Q3: If we located the context, but the selection is too different, what do we do? Do we "track back", and try to locate a different context?**

(to be continued)

## To be decided by running some experiments ##

* What MatchDistance and MatchThreshold to use on the _Location phase_ ? (Question goes for both prefix and postfix.)
* What is the limit of the Levenshtein distance we can accept in the _Verification phase_? (Maybe as a function of the length of the text.)
* Is the performance acceptable? How much time does it take to re-attach an 'average' number of annotations on an 'average' page? What load does this put on the browser?
* What kind of situations can be handled by this approach?

## Proposed optimizations ##

* Maybe if the position changes, we could update the data in the DB, so that new visitor's browsers will reattach the modified anchoring points faster. 
    * A challenge here is that pages that have different views with the same [canonical URL](http://support.google.com/webmasters/bin/answer.py?hl=en&answer=139394) might send conflicting signals. For instance [this WaPo article](http://www.washingtonpost.com/politics/tea-party-stays-on-the-sidelines-as-obama-republicans-in-congress-tackle-fiscal-cliff/2012/12/23/9f82a0d0-4b7e-11e2-a6a6-aabac85e8036_story.html) can be accessed many ways.  Here's the [single-page printable version](http://www.washingtonpost.com/politics/tea-party-stays-on-the-sidelines-as-obama-republicans-in-congress-tackle-fiscal-cliff/2012/12/23/9f82a0d0-4b7e-11e2-a6a6-aabac85e8036_print.html).  Here's [page two](http://www.washingtonpost.com/politics/tea-party-stays-on-the-sidelines-as-obama-republicans-in-congress-tackle-fiscal-cliff/2012/12/23/9f82a0d0-4b7e-11e2-a6a6-aabac85e8036_story_1.html) of the article.  All have the same canonical URL.  We would associate any annotation with that same URL, and attempt to reattach any annotation made to any of the pages.  That's a good thing because it means you don't have to be on exactly the same version of the page to see the annotations made to any other, but it makes the question of trying to attach efficiently using original position a difficult one-- and of course updating the position an even trickier question.

## Implementation ##

The experimental implementation of the requested features lives in the [inner-peace demo](https://github.com/csillag/inner-peace). (This is going to be merged into the application.)

See the [live demo](http://s3.amazonaws.com/inner-peace-demo/index.html). (It loads a little slowly, because of heaps of uncompressed JS and on-the-fly CoffeeScript compilation. Will be way faster in the production version.)

Unfortunately, the README file is a little obsolete. About the structure of the code:

* There is a library called "dom-text-mapper", which is responsible for
  scanning the DOM and creating the DOM element <-> text position mapping,
  and projecting ranges back to the DOM. This library has no dependencies.

* There is a library called "dom-text-matcher", which can search for text in the DOM,
  and highlight/select the result. This library depends on the dom-text-mapper library
  for the DOM mapping, and can use several different text matching engines.
  For fuzzy matching, it depends on our modified version of the d-m-p library.

* The demo app is called "dom-text-matcher-demo". (Formerly: inner-peace-demo)

