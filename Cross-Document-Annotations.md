Cross Document Annotations
==========================

Fuzzy annotations now allow annotation targets to be independent of the DOM.
This means that if we know a resource r1 is the same (more on sameness later)
as a resource r2, then all the annotations for r1 are also about r2, and now 
they can now be displayed (yay). When a user is viewing annotations for r1 they 
should ideally also see annotations that have been made of r2. 

For example when a user annotates 

    https://peerj.com/articles/53/ 
    
they should also see annotations for 

    https://peerj.com/articles/53.pdf
    
and vice-versa, since they are they are different representations (html and pdf)
of the same article. Resources that are the same need not live at the same 
domain/website.  For example a user viewing annotations for 

    http://arxiv.org/abs/1303.2601 

would also want to see annotations for

    http://www.sciencemag.org/content/early/2013/03/06/science.1231502.full

For this to work we need:

* a way of discovering when resources are "the same" thing
* a place to record these relationships
* a mechanism for retrieving all annotations for a given resource

Current State
-------------

In the current code base there is a single call to get annotations that target 
a resource when the annotator loads. This uses the annotator-store search REST 
API to search for all the annotations that have been made for a given URL. 
There is also a hack in our extension of Annotator to infer related PeerJ URLs 
for PDF and HTML documents, and to search them by URL as well.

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

Solution A
----------

One possible solution to the problem would be to modify the way annotations
are stored in ElasticSearch so that multiple URIs could be recorded for a
given annotation. For example:

    {
        "text": "My Annotation!", 
        "uri": ["http://arxiv.org/abs/1303.2601", "http://www.sciencemag.org/content/early/2013/03/06/science.1231502.full"], 
        "target": [ ... ],
        "consumer": "00000000-0000-0000-0000-000000000000", 
        "updated": "2013-03-20T08:40:52.883237+00:00", 
        "permissions": {...},
        "created": "2013-03-20T08:40:52.883208+00:00", 
        "user": "acct:edsu@localhost:5000"
    }

This would involve updating the Annotator so that it was able to detect when 
there were multiple URLs for the same thing, and updating the annotation-store
so that it allows multiple URIs to be posted via the API. When a user looked
for annotations for a given URL the search API call to the store would then
return all annotations. 

The primary difficulty in this scenario is in the detection of when a resource
identified with a URL is equivalent, or the same as, a resource at another URL.
We could create an Annotator plugin that looks for other URLs expressed as 
canonical or alternate <link> elements, and URLs expressed in microdata or RDFa.
In addition the DOI (which is of particular importance to the scholarly 
community) is sometimes embedded in the current location URL, or expressed 
in metadata. All identified URLs would then be posted as part of the payload
when creating an annotation. Hypothesis could also post best practices to help
guide publishers on how to make their content more widely annotatable, perhaps
simply encouraging the use of <link> elements.

The downside to this approach is that the equality of the URIs needs to be
expressed in *every* annotation. So if the annotator is at
https://peerj.com/articles/53/ and is able to figure out that it is equivalent
to https://peerj.com/articles/53.pdf it can persist that to the store. And when
a user is annotating https://peerj.com/articles/53.pdf they will see the
annotations that were made of https://peerj.com/articles/53/. This works. But 
if a user is at https://peerj.com/articles/53.pdf and is unable to determine 
(unless we start scraping PDFs) that it is the same as 
https://peerj.com/articles/53/ then they will not be able to persist this
equality to the store. Then when someone is searching for annotations of
https://peerj.com/articles/53/ they will not discover the annotations that were
made of the PDF, when the Annotator searches by https://peerj.com/articles/53/
We could run a background process to look for URI equivalences in annotations
and update any annotations which lack the equivalences.

Another downside to this approach is that it is less likely to work in
distributed scenarios, such as the arxiv.org/sciencemag.org scenario above. It 
is much less likely that organizations will be willing to embed
<link> elements to each other in their Web pages. Although linking using DOIs
might be possible.

Solution B
----------

Another way of solving this problem would be to create a similar Annotator
plugin as in Solution A, but in addition to looking for equivalent URLs it 
would look for *any* metadata it could find about the document, and post it 
along with the Annotation. When the annotation-store receives the annotation
which includes metadata about the document being annotated (the target) it 
would persist the annotation as it currently does but also persist the document's
metadata as a separate ElasticSearch document:

    {
        "uri": ["doi:10.77117/peerj.53", "https://peerj.com/articles/53/", "https://peerj.com/articles/53.pdf"],
        "title": "Significant changes in the skin microbiome mediated by the sport of roller derby",
        "date": "2013-03-12",
        "doi": "10.7717/peerj.53",
        "language": "en",
        "pdf_url": "https://peerj.com/articles/53.pdf",
        "fulltext_html_url": "https://peerj.com/articles/53",
        "volume": "1",
        "firstpage": "e53",
        "keywords": "Microbial biogeography; Contact sport; Human microbiome; Microbial ecology; Skin microbiology; Microbial dispersal",
        "journal_title": "PeerJ",
        "journal_abbrev": "PeerJ",
        "publisher": "PeerJ Inc.",
        "issn": "2167-8359",
        "author": "James F. Meadow",
        "author_institution": "Biology and the Built Environment Center, Institute of Ecology and Evolution, University of Oregon, Eugene, OR, USA",
        "author_email": "jfmeadow@gmail.com",
        "author": "Ashley C. Bateman",
        "author_institution": "Biology and the Built Environment Center, Institute of Ecology and Evolution, University of Oregon, Eugene, OR, USA",
        "author": "Keith M. Herkert",
        "author_institution": "Biology and the Built Environment Center, Institute of Ecology and Evolution, University of Oregon, Eugene, OR, USA",
        "author_institution": "Oregon Health & Science University, Portland, OR, USA",
        "author": "Timothy K. O‚ÄôConnor",
        "author_institution": "Biology and the Built Environment Center, Institute of Ecology and Evolution, University of Oregon, Eugene, OR, USA",
        "author_institution": "Department of Ecology and Evolutionary Biology, University of Arizona, Tucson, AZ, USA",
        "author": "Jessica L. Green",
        "author_institution": "Biology and the Built Environment Center, Institute of Ecology and Evolution, University of Oregon, Eugene, OR, USA",
        "author_institution": "Santa Fe Institute, Santa Fe, NM, USA",
        "description": "Diverse bacterial communities live on and in human skin. These complex communities vary by skin location on the body, over time, between individuals, and between geographic regions. Culture-based studies have shown that human to human and human to surface contact mediates the dispersal of pathogens, yet little is currently known about the drivers of bacterial community assembly patterns on human skin. We hypothesized that participation in a sport involving skin to skin contact would result in detectable shifts in skin bacterial community composition. We conducted a study during a flat track roller derby tournament, and found that teammates shared distinct skin microbial communities before and after playing against another team, but that opposing teams‚Äô bacterial communities converged during the course of a roller derby bout. Our results are consistent with the hypothesis that the human skin microbiome shifts in composition during activities involving human to human contact, and that contact sports provide an ideal setting in which to evaluate dispersal of microorganisms between people."
    }

This example uses the Highwire Press citation metadata that publishers (like
PeerJ) embed for Google Scholar. In addition I added the uri property, which 
collects together the various URIs that were discovered. When the 
annotator-store receives a request for annotations that mention 
https://peerj.com/articles/53/ it will first look for metadata about 
https://peerj.com/articles/53/ to get the full set of URLs, and then search 
for all of the URLs when collecting together annotations. One could also 
imagine some backend processes that ocasionally walk the metadata and 
attempt to merge records that seem to be the same thing. The primary 
disadvantages here are: the additional ElasticSearch 
query every time annotations are requested for a given URI; deciding on what 
metadata to collect, and whether or not to normalize it.

Recommendation
--------------

Solution A is simpler in principle, but as discussed it has the problem of
annotation equivalences needing to be expressed in every annotation. Solution B
is a bit more work, since it involves introducing a new document type to
ElasticSearch, and an additional query. But solution B provides a better 
avenue for future growth if Hypothesis wants to start collecting metadata about
the documents being annotated. It also provides a possible integration point
with using a tool like Zotero for collecting metadata from Web resources.
