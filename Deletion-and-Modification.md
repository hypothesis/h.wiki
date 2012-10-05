### Deletion and Modification.

Annotations should be able to be modified and deleted after they’re created.  The question is exactly how, when and by whom.

Though we imagine many potential subsequent refinements to these two features, starting simply seems prudent.

### Deletion vs. Flag for Deletion

_Deletion_

A proposal is that annotations should only be able to be deleted outright by their authors—and then deleted completely only when those deletions have not been replied to by others.

A delete control would probably be available within the sidebar, at the location of the specific annotation... perhaps grouped among the others that appear at upper right on hover.

If an annotation has been replied to by someone else, then a deletion request should be accompanied by a rationale for the deletion, which would be displayed instead, and the deletion should have a negative impact on the users reputation.  Any preceeding negative (meta) moderation that had already taken place, along with reputation impact, would persist despite the request for deletion.

In effect, the annotation data structure itself would remain, but the original body would be (replaced?) by the rationale for deletion.  Both the original date of creation and the deletion request date should probably be preserved somehow.

No further direct annotations of the deleted annotation would be permitted.

_Flag for Deletion_

If another user with sufficiently high reputation (i.e. an administrator) wants to delete an annotation, they would **flag** it for deletion, and provide a rationale.   

A Flag for Deletion option might be available within the list of other flags still TBD, but likely also in the upper right group of controls available on hover.

One can imagine different reputation levels might have different privileges. Flags by some might result in deletion immediately, others might require a concurring metamoderation. If the annotation had already been replied to, the rationale would be displayed instead.  

### Modification

Similarly.  If an annotation has not been replied to, it should be able to be modified without restriction.  Otherwise, it should only be able to be amended.  The display should include a “Modified on (date/time)” stamp, and then the subsequent text.