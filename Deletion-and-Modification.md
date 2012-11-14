Annotations should be able to be modified and deleted after they’re created.  The question is exactly how, when and by whom.

Though we imagine many potential subsequent refinements to these two features, starting simply seems prudent.

### Deletion

Annotations should be able to be deleted outright by their authors.

A delete control would probably be available within the sidebar, at the location of the specific annotation... perhaps grouped among the others that appear at upper right on hover.

Selecting delete reveals a [confirm/cancel dialog](http://jtremback.github.com/fakebarDos/build-6bba203/index.html) (hover over user "woah2" select triangle control at right), along with a text entry box that allows a rationale to be provided.  Any preceding negative (meta) moderation that had already taken place, along with reputation impact, would persist despite the request for deletion.

In effect, the annotation data structure itself would remain, but the original body would be (replaced?) by the rationale for deletion.  The user's name and the original date of annotation will be obscured.  The username will be replaced by "[deleted]" and the date will be replaced with the deletion date.

No further direct annotations of the deleted annotation would be permitted. 

### Editing
An annotation should be able to be modified without restriction. The option to do this will be in the same location as the delete function. A text entry box should appear allowing full editing, and on confirmation, the new text should appear.  Edited annotations will include an "Edited on (date/time)” stamp, as well as a link to the original text.

### Flag for Deletion

If another user with sufficiently high reputation (i.e. an administrator) wants to delete an annotation, they would **flag** it for deletion, and provide a rationale.   

A Flag for Deletion option might be available within the list of other flags still TBD, but likely also in the upper right group of controls available on hover.

One can imagine different reputation levels might have different privileges. Flags by some might result in deletion immediately, others might require a concurring metamoderation. If the annotation had already been replied to, the rationale would be displayed instead. 

### Flag for Deletion
This is based on the principle that some annotations are so bad, they shouldn't exist (spam, obnoxious trolling). Ideally, the rep system would take care of this by sending those annotations straight to the bottom. 

However, on some pages, there will only be a few annotations. So even if the bad annotations are sent to the bottom, they'd still be visible, resulting in "[broken windows](http://en.wikipedia.org/wiki/Broken_windows_theory)". To counteract this, annotations that have gotten a certain amount of negative feedback could be automatically collapsed. 

The other downside to this scheme is that users may not want to invest the effort in replying with a conventional reply to something that is clearly junk (blatant spam).

For this, "Flag for Deletion" comes into play. The "Flag for Deletion" button is for things that are clearly and unambiguously spam. The deletion flag is then passed to a metamoderator or two, who only need to verify that it is indeed spam for it to be deleted. This unambiguous definition keeps things clear, allowing the metamoderator to make a quick decision, reducing the load that spam inflicts upon the community. The key to this is keeping the definition of posts that can be flagged for deletion very clear.