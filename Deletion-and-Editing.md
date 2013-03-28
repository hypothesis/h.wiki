Annotations should be able to be modified and deleted after they’re created.  The question is exactly how, when and by whom.

Though we imagine many potential subsequent refinements to these two features, starting simply seems prudent.

### Hiding, Deletion, and Blanking

Annotations should be able to be **blanked**, if they are no longer relevant, without the history being deleted.

They should also be able to be **deleted** outright by their authors, at least from repositories that respect "delete" updates.  (some archives may still keep those earlier revisions.)

A delete control would probably be available within the sidebar, at the location of the specific annotation... perhaps grouped among the others that appear at upper right on hover.

Selecting delete reveals a [confirm/cancel dialog](http://jtremback.github.com/fakebarDos/build-82150b4/index.html) (hover over user "woah2" select triangle control at right), along with a text entry box that allows a rationale to be provided.  Any preceding negative (meta) moderation that had already taken place, along with reputation impact, would persist despite the request for deletion.

In effect, the annotation data structure itself would remain, but the original body would be (replaced?) by the rationale for deletion.  The user's name and the original date of annotation will be obscured.  The username will be replaced by "[deleted]" and the date will be replaced with the deletion date.

Here is a little [external discussion](http://informationarchitects.net/blog/twitterror/) about this phenomenon w/ respect to twitter.  (Thanks to Laurian for this).

No further direct annotations of the deleted annotation would be permitted. 

Finally, annotations which are spam or vandalism should be **hidden** - they should not appear at all unless someone toggles on a pref to view them. 

### Editing
An annotation should be able to be modified without restriction. The option to do this will be in the same location as the delete function. A text entry box should appear allowing full editing, and on confirmation, the new text should appear.  Edited annotations will include an "Edited on (date/time)” stamp, as well as a link to the original text.

### Flag for Hiding
This is based on the principle that some annotations are so bad, they shouldn't exist (spam, obnoxious trolling). Ideally, the rep system would take care of this by sending those annotations straight to the bottom. 

However, on some pages, there will only be a few annotations. So even if the bad annotations are sent to the bottom, they'd still be visible, resulting in "[broken windows](http://en.wikipedia.org/wiki/Broken_windows_theory)". Also, users may not want to invest the effort in replying with a conventional reply to something that is clearly junk (blatant spam). 

One countermeasure is that annotations that have gotten a certain amount of negative feedback could be automatically collapsed, and only visible when deliberately uncollapsed. 

Also, if another user with sufficiently high reputation (i.e. an administrator) wants to hide an annotation, they would **flag** it for deletion or hiding, and provide a rationale.   

A Flag for Deletion option would be available within the list of miscellaneous options at extreme right, within the group of controls available on hover.  

One can imagine different reputation levels might have different privileges. Flags by some might result in deletion immediately, others might require a quick concurring metamoderation. If the annotation had already been replied to, the rationale would be displayed instead. (Similar to the behaviour described in Delete above)