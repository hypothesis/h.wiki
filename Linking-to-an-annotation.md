## Overview

Annotations should be able to be linked to directly with a unique URI.  This includes replies to annotations (which are structurally annotations themselves).  For the sake of simplicity, we'll refer to both root annotations and their replies collectively as annotations here.

Currently hypertext link anchors do not support the ability for outside individuals to effectively specify arbitrary sub-page text selections, nor do they support directives for the browser to fetch annotations from remote stores to overlay against those selections.  Thus, until such a time as we have these capabilities, linking to annotations requires an intermediary service, such as hypothes.is, to receive the click request and then attempt to fulfill it by juxtaposing the annotation together with the context to which it refers.

## Getting the link to an annotation or a reply

All annotations will have a share icon visible on hover in the detail view after they are created. Hovering over the share icon specifically will expose a link which can be pasted into any communication (hypertext anchor, tweet, post, etc).  This link should be as short as possible (e.g. https://hpt.is/a/Ju7fYlNd9s).

## Linking to a selection

Grabbing a link to a text selection that has no annotation body is a special case of linking to an annotation. This is effectively a highlight--i.e. an annotation with a selector and no body. Since users may want to do this frequently, a special button could possibly be introduced (the right button on the picture): 

[NOTE: A problem here is how the link will be copied to the clipboard.  Currently, the consensus is that this can only be done with Flash, unless the user explicitly invokes a Ctrl-C on a selected or highlighted URL.  Can someone verify this?  I think we're all pretty sure we don't want any Flash in h.  If this is indeed true, then a window, either in the sidebar or elsewhere needs to appear with the link selected.]

!['Link to Selection' button](http://www.hcs.harvard.edu/~ibtp/h/link_to_annotation.png)

As the annotation that will result in this will have no body, it could be displayed more succinctly, for example as follows:

[NOTE... Bodyless or regular annotations may all have links to them, why should only bodyless get a special link symbol? Perhaps there is another way to indicate this.]

![Succinct bodyless annotation display](http://www.hcs.harvard.edu/~ibtp/h/link_to_annotation_sidebar.png)

## Link syntax

A question is what is the regular long form link syntax?  I've suggested one above, but we should be explicit about it.  

Proposal:  [domain]/a/[annotationID]

The /a/ is important to give us the freedom to use root namespace for other functions in the future.  But what format should the [annotationID] be in, and how long?  Should it be a fixed length, or should it grow as address space fills? 

## Previewing a link

[NOTE: A problem here is that highlighting is only done when the tab is clicked or annotations are hovered in the sidebar. With our current approach this preview would not work. Also, what if there are 10 annotations on the same sentence?  Preview gets messy. This may be challenging to do like this.]

Instead of following a link - which may lead to difficulties, as described in the next section - a preview of the 'target' text be useful, and save the user from having to load and navigate between many pages.

![Link Preview](http://www.hcs.harvard.edu/~ibtp/h/link_preview.png)

## Following a link

Clicking on a link to an annotation might result in several different behaviors.

### With extension installed

If the user clicking a hypothes.is link has our extension installed, clicking an h. annotation link should take them to the source page in question (http://nytimes...), scroll that page to the source selected by the annotation (or its great-grandparent, for instance if its not the root annotation), pop out the sidebar and show the annotation linked to, along with the direct parent of that annotation (which may be the selected source text, or may be another annotation it is a reply to).

### Without extension installed

Without the extension, because of cross-domain restrictions, we cannot actively scroll the source to the relevant selection.  However, it's likely still favorable if possible to show the source, positioned at its top, in a frame if necessary with the sidebar in detail view popped out.

Some sites don't like being stuck in a frame and will try to break out (the nytimes among them).  For these sites, if the user doesn't have the extension installed, we may need to create an interstitial/landing page for the user to be directed to instead.  One requirement for this would probably be that we maintain a table/directory of sites that cannot be framed and reference this in determining which version to show users.

