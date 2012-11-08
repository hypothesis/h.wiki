### Deletion and Modification.

Annotations should be able to be modified and deleted after they’re created.  The question is exactly how, when and by whom.

Though we imagine many potential subsequent refinements to these two features, starting simply seems prudent.

### Self Deletion

A proposal is that annotations should only be able to be deleted outright by their authors—and then deleted completely only when those deletions have not been replied to by others.

A delete control would probably be available within the sidebar, at the location of the specific annotation... perhaps grouped among the others that appear at upper right on hover.

If an annotation has been replied to by someone else, then a deletion request should be accompanied by a rationale for the deletion, which would be displayed instead, and the deletion should have a negative impact on the users reputation.  Any preceding negative (meta) moderation that had already taken place, along with reputation impact, would persist despite the request for deletion.

In effect, the annotation data structure itself would remain, but the original body would be (replaced?) by the rationale for deletion.  Both the original date of creation and the deletion request date should probably be preserved somehow.

No further direct annotations of the deleted annotation would be permitted. 

### Amendment
Similarly.  If an annotation has not been replied to, it should be able to be modified without restriction.  Otherwise, it should only be able to be amended.  The display should include a “Amended on (date/time)” stamp, and then the subsequent text.

### Flag for Deletion

If another user with sufficiently high reputation (i.e. an administrator) wants to delete an annotation, they would **flag** it for deletion, and provide a rationale.   

A Flag for Deletion option might be available within the list of other flags still TBD, but likely also in the upper right group of controls available on hover.

One can imagine different reputation levels might have different privileges. Flags by some might result in deletion immediately, others might require a concurring metamoderation. If the annotation had already been replied to, the rationale would be displayed instead. 

***
###Interpretation discussed by tilgovi and jtremback on IRC at one point (i may be misinterpreting tilgovi's idea)

###Self Edit

The user can edit however they want, including deleting the whole body, however there is a link to reveal the original annotation. At the expense of some reputation, the user can choose to omit the link to the original, effectively deleting it.

***
###Jtremback's interpretation 1
Made some changes that I believe simplify the process.

### Self Edit/Delete
I propose that we simply allow users to edit their own annotations using the pen icon that is normally used to reply to other's annotations, possibly with some minor visual changes to indicate the different functionality.

If a user wishes to delete their annotation entirely, they simply delete the whole body.

This preserves a record of the annotation having occurred and preserves the tree structure. The downside to this is that it cheapens deletion. To counteract this, editing the content could carry a reputational cost.

### Amendment
Similarly.  If an annotation has not been replied to, it should be able to be modified without restriction.  Otherwise, it should only be able to be amended.  The display should include a “Amended on (date/time)” stamp, and then the subsequent text.

### Flag for Deletion
This is based on the principle that some annotations are so bad, they shouldn't exist. Ideally, the rep system would take care of this by sending those annotations straight to the bottom. 

However, on some pages, there will only be a few annotations. This would result in the bad annotations being sent to the bottom, but still being visible, making hypothes.is look bad. To counteract this, annotations that have gotten a certain amount of negative feedback could be automatically collapsed. 

The other downside to this scheme is that users may not want to invest the effort in replying with a conventional reply to something that is clearly junk (blatant spam).

For this, "Flag for Deletion" comes into play. The "Flag for Deletion" button is for things that are clearly and unambiguously spam. The deletion flag is then passed to a metamoderator or two, who only need to verify that it is indeed spam for it to be deleted. This unambiguous definition keeps things clear, allowing the metamoderator to make a quick decision, reducing the load that spam inflicts upon the community. The key to this is keeping the definition of posts that can be flagged for deletion very clear.