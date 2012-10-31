## Overview

Annotations should be able to be linked to directly with a unique URI.  This includes replies to annotations (which are structurally annotations themselves).  For the sake of simplicity, we'll refer to both root annotations and their replies collectively as annotations here.

Currently hypertext link anchors do not support the ability for outside individuals to effectively specify arbitrary sub-page text selections, nor do they support directives for the browser to fetch annotations from remote stores to overlay against those selections.  Thus, until such a time as we have such capabilities, linking to annotations requires an intermediary service, such as hypothes.is, to receive the click request and then attempt to fulfill it by juxtaposing the annotation with the context to which it refers.

## Getting the link 

All annotations will have a share icon visible on hover in the detail view after they are created. Hovering over this link will expose a link which can be pasted into any communication (hypertext anchor, tweet, post, etc).  There may also be a shorten function which would take a regular link (https://hypothes.is/a/Ju7fYlNd9s) and create something shorter+

## Link syntax

A question is what is the regular long form link syntax?  I've suggested one above, but we should be explicit about it.  

Proposal:  [domain]/a/[annotationID]

I think the /a/ is important to give us the freedom to use root for other functions in the future.  But what format should the [annotationID] be in?  My guess is that it should be a long enough hash that there's less of a chance that people could cycle sequentially through (for instance) numbers, and guess at annotation IDs.  Obviously any sufficiently constrained namespace or hash-space can be explored, but with techniques like rate limiting we can probably sufficiently address such explorations.  

## Following a link

Clicking on a link to an annotation might result in several different behaviors.

### With extension installed

If the user clicking a hypothes.is link


