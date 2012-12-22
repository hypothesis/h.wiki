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
2. **Locating phase**: for each annotation, we do a _fuzzy-search_ (in the text of the current page) for the stored prefix and postfix. We try to locate where they went. We are starting at the stored location, and move from there. **Question group 1: What distance limit do we set here? And what match threshold? When searching for the postfix, do we factor in where the prefix was found? How much variation  of the prefix-postfix distance, when deciding whether to accept the postfix?** If the prefix and postfix was located, and the locations were accepted, then we move to the _verification phase._ **Q2: What happens if we can't find a satisfactory match here?**
3. **Verification phase**: for each annotation, we take the current text between the located prefix and postfix, and compare it with the stored body. If the Levenshtein distance is acceptable (**Q3: what is the limit here?**), we have our anchor. (When showing the quote, we can show a visual diff, computed from the stored body and what was found.) **Q4: If we located the context, but the body is too different, what do we do? Do we "track back", and try to locate a different context?**

(to be continued)
