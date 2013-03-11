This page collects links to documents about integrating with other services. The target audience is developers who want to add functionality to the platform or add annotation to their own services and sites.

### Integrating the client into an existing site

(TODO)

### Integrations with other services
## Zotero
As far as I know, the major concerns of Zotero are:
- Storing and searching items in a library
- Assigning user-supplied metadata to these items
- Exporting the metada in some common bibliogaphic formats

Additional, it appears Zotero allows to store notes.

So what's the relationship to h?

To the extent notes in Zotero can accommodate the richness of an
annotation, it could be a storage backend for h. Notes are page-level
annotations, at least. We could allow Zotero users with existing
libraries to import their notes as annotations.

However, I suspect that greater value for h can be realized through
focusing on, say, atom feeds of annotations. Then, a dedicated power
user could probably write IFTTT workflows to sync their Zotero notes
as page-level annotations, but they'd probably still have to save the
pages to their Zotero library manually, first.

I don't see anything in the Zotero repositories that looks like it
extracts any bibliographic information automatically in a web client.
Therefore, doing anything around bibliographic metadata in the
front-end of h is going to involve building UI for tagging and
metadata entry, and in that case, I'd say just go prototype it and
don't worry about the design details. I would rather see you prototype
than get mired in wiki and email discussions for days or weeks. This
actually has nothing to do with Zotero, though.

from the perspective of h, I have two long-term goals to frame these
sorts of integrations:
 - Provide sources for enhancement
 - Provide storage connectors

I know Zotero can store bookmarks with bibliographic metadata*. What
would be very interesting would be to export the data in existing
Zotero libraries *as annotations*.

What needs to change on our side is to store the content type for the
body of an annotation. Then we can have machine annotations which
store data. One of the existing Zotero serializations would be
appropriate to place in the body of an annotation at that point. With
that translation handled, it would be appropriate to implement a
Zotero web library compatibility on the backend so existing Zotero
user interfaces could export directly to an annotation store, if
that's desired.