Cross Representation Annotations
================================

In his [presentation](http://iannotate.org/13/1_Mac_Stenning_Annotator.pdf) at [iAnnotate 2013](http://iannotate.org) Nick Stenning identified the annotation of documents, independent of formats, as one of the "Hilbert Problems" of annotation on the Web. [Fuzzy anchoring](https://github.com/hypothesis/h/wiki/fuzzy-anchoring) is a big step in the direction of allowing  annotation targets to be independent of the  DOM. This means that if we know a resource r1 is the same (more on sameness later) as a resource r2, then all the annotations for r1 are  also about r2, and now they can now be displayed (yay). When a user is  viewing annotations for r1 they should ideally also see annotations 
that have been made of r2. 

For example when a user annotates 

    https://peerj.com/articles/53/ 

they should also see annotations for 

    https://peerj.com/articles/53.pdf

and vice-versa, since they are they are different representations (html 
and pdf) of the same article. Resources that are the same need not live 
at the same domain/website.  For example a user viewing annotations 
for 

    http://arxiv.org/abs/1303.2601 

would also want to see annotations for

    http://www.sciencemag.org/content/early/2013/03/06/science.1231502.full

For this to work we need:

* a way of discovering when resources are "the same" thing
* a place to record these relationships
* a mechanism for retrieving all annotations for a given resource

Current State
-------------

In the current code base there is a single call to get annotations that 
target a resource when the annotator loads. This uses the 
annotator-store search REST API to search for all the annotations that 
have been made for a given URL. 

There is also a hack in our extension of Annotator to infer related 
PeerJ and eLife URLs for PDF and HTML documents, and to search them by 
URL as well.

At the moment each annotation is represented as a single ElasticSearch 
document. These documents are structured such that each one

* has one body (text)
* has one author (user)
* has one update time (updated)
* has one set of permissions (permissions)
* is associated with one document (uri)
* has multiple targets within that document (targets), although in practice we
  only use one.
* each target can have multiple selectors, we currently store 3 (RangeSelector,
  TextQuoteSelector, TextPositionSelector)
* has one consumer (the agent that created the annotation?)

Solution
--------

If we extend the annotator-store to model the documents that are being 
annotated, in addition to the annotations themselves, we will have a place to 
record the multiple URLs that are available for a given document. Modeling 
documents in the annotator-store may also provide a useful place to record 
additional metadata extracted from HTML (meta tags, microdata, RDFa, etc.) as
use cases that involve knowing more about the documents being annotated 
become important. The term *document* is being used here not to refer to 
specific representations of a resource (html, pdf) but as a generic term 
for the unit of knowledge denoted by the document:

> In Library and information science and in documentation science, a"document" 
> is considered a basic theoretical construct. It is everything which may be 
> preserved or represented in order to serve as evidence for some purpose. 
> [Wikipedia](http://en.wikipedia.org/wiki/Document)

The idea is to introduce a minimal metadata model that will be able to record 
the title, authors, and URIs for a given document. The annotator will extract
this information initially from [Google Scholar metadata](http://scholar.google.com/intl/en-US/scholar/inclusion.html#indexing)
and POST it to the annotator-store alongside the annotation information:

```javascript
{
  "uri": "https://peerj.com/articles/53/", 
  "permissions": { ... }
  "target": [ ... ]
  "text": "Ok.", 
  "user": "acct:edsu@dev.hypothes.is",
  "document": {
    "type": "article",
    "title": "Significant changes in the skin microbiome mediated by the sport of roller derby",
    "creator": [
      {
        "name": "James F. Meadow",
        "email": "jfmeadow@gmail.com"
      },
      {
        "name": "Ashley C. Bateman",
      },  
      {
        "name": "Keith M. Herkert"
      },
      {
        "name": "Timothy K. O'Connor"
      },
      {
        "name": "Jessica L. Green"
      }
    ],
    "link": [
      {
        "href": "https://peerj.com/articles/53/",
        "type": "text/html"
      },
      { 
        "href": "https://peerj.com/articles/53.pdf",
        "type": "application/pdf"
      }
      {
        "href": "doi:10.7717/peerj.53",
        "type": "text.html"
      }
    ]
  }    
}
```

When the annotator-store receives this annotation it will persist the 
annotation as it currently does, but will also persist a new ElasticSearch
document representing the document, which will have this mapping:

```javascript
{
  "document": {
    "properties": {
      "annotator_schema_version": {
        "type": "string"
      },
      "created": {
        "format": "dateOptionalTime",
        "type": "date"
      },
      "creator": {
        "properties": {
          "name": {
            "type": "string"
          },
          "email": {
            "type": "string"
          }
        }
      },
      "link": {
        "properties": {
          "href": {
            "type": "string"
          },
          "type": {
            "type": "string"
          }
        }
      },
      "title": {
        "type": "string"
      },
      "updated": {
        "format": "dateOptionalTime",
        "type": "date"
      }
    }
  }
}
```

The current hack in the annotator to look up multiple URLs (PeerJ, eLife) will
be reverted back to only asking for annotations for the current location of the
browser. 

    https://hypothes.is/api/search?limit=1000&uri=https://peerj.com/articles/53/

However the annotator-store will be adjusted to first search for the Document
by the URL (https://peerj.com/articles/53/) and get back the full set of 
URIs (https://peerj.com/articles/53/, https://peerj.com/articles/53.pdf, 
doi:10.7717/peerj.53) and then use that full set when querying for annotations.

I have created [#360](https://github.com/hypothesis/h/issues/360) to track progress for this task, 
which may need to be broken out into multiple issues later. 

Publisher Best Practices
------------------------

For document metadata extraction to work well we will want to 
encourage/reinforce best practices for publishers to embed information 
about their publications. The aim here is to not create a new metadata 
encoding scheme, but to leverage popular existing patterns that are 
already deployed on the Web. Since annotation is of primary interest to the 
academic research community, and articles are a big part of scholarly 
communication on the Web, the initial target for hypothes.is' metadata 
extraction will be Highwire Press meta tags, as popularlized by 
[Google
Scholar](http://scholar.google.com/intl/en-US/scholar/inclusion.html#indexing).
The obvious advantage here is that lots of publishers, institutional
repositories are already Highwire Press meta tags for the purposes of 
search engine optimization (to drive content to their sites from Google).

However annotation is not limited to articles, or to the scholarly community. So
we will want to leave the door open to encouraging publishers to
[schema.org](http://schema.org) microdata/RDFa, as well as 
[Facebook OpenGraph
objects](https://developers.facebook.com/docs/opengraph/using-objects/) RDFa.