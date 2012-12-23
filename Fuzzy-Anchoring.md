# Design notes for the Fuzzy Anchoring solution #

(This is a draft, not finalized in any way, it does not even contain all the bits that has already been discussed. Please don't use it in any way.)

## Task: ##

Given a (stored) annotation, and a web page, decide
* where the annotation should be re-attached
* exactly what has changed (both in the annotation and the body)
* whether we should reattach the annotation at all

## Input: ##

For each annotation, we will store:
* The original content of the body
* The (32-char long) prefix that was immediately before the body
* The (32-char long) postfix that was immediately after the body
* The original position of the start and end of the selection (both as xpath/offset, and as absolute character count (counted in display-cleaned content text)

## Proposed algorithm ##

The process of finding the anchor consists of three phases:

1.  **Scanning phase**: when the content of the document is available (and finalized), we analyze the whole document, and compute the mapping between the DOM elements, and absolute character positions. This needs to be done only once.
2. **Locating phase**: for each annotation, we do a _fuzzy-search_ (in the text of the current page) for the stored prefix and postfix. We try to locate where they went. We are starting at the stored location, and move from there. **Q1: When searching for the postfix, do we factor in where the prefix was found? How much variation of the prefix-postfix distance can we allow, when deciding whether to accept the postfix?** If the prefix and postfix was located, and the locations were accepted, then we move to the _verification phase._ **Q2: What happens if we can't find a satisfactory match here?  What happens if we find the prefix but not the postfix, or vice versa?**  
3. **Verification phase**: for each annotation, we take the current text between the located prefix and postfix, and compare it with the stored body. If the Levenshtein distance is acceptable, we have our anchor. When showing the quote, we can show a visual diff, computed from the stored body and what was found. **Q3: If we located the context, but the body is too different, what do we do? Do we "track back", and try to locate a different context?**

(to be continued)

## To be decided by running some experiments ##

* What MatchDistance and MatchThreshold to use on the _Location phase_ ? (Question goes for both prefix and postfix.)
* What is the limit of the Levenshtein distance we can accept in the _Verification phase_? (Maybe as a function of the length of the text.)
* Is the performance acceptable?
* What kind of situations can be handled by this approach?
