## Overview

Hypertext links generally point to the top of documents and other web-connected media. Intra-document anchors exist, but these usually are established at fixed places by the author of the original document, and are not useful for others in pointing to arbitrary locations in documents they do not create.

Recently, annotation has emerged as an important new way for others to point into things and contribute independent thinking and other kinds of useful information. Central to the success and interoperability of annotation standards such as Open Annotation (openannotation.org) is the adoption of a long-term, stable approach (or possibly approaches) to anchoring annotations by selecting fragments that are robust against changes over time in the underlying document. This is referred to as intra-document anchoring.

A related, but different problem is that often documents exist in multiple formats (HTML, PDF, DOC, TXT, etc), or may be accessible in paginated or unpaginated versions. It would be helpful if an annotation created in one would also be automatically visible in the other. Also, often the same or nearly the same content (for instance with line numbers in one place, but without in another) may be available in many places (e.g. The Bible, Shakespeare, US constitution, popular song lyrics, news stories, or other examples of widely disseminated information). Should we seek ways of enabling the shared annotation of these type of documents wherever they exist? This class of problems collectively are referred to as inter-document anchoring or also content-based anchoring (aka the content addressable web).

## Approaches

Over the years there have been a range of suggested solutions to some or all of these problems, including [Purple Numbers][73], XPath and XPointer, the [NY Times’ Emphasis project][53], and many, many more (we’ve included a reading list at the end). Also, importantly, some have proposed strategies for how to combine solutions with a confidence metric for whether the anchor is still valid, depending on minor or major changes in the underlying document, and how to fail gracefully if the anchor can no longer be reliably matched.

We acknowledge the wide range of previous work in this field over the past decades, and we can imagine using a variety of existing strategies in combination to provide a robust solution to these problems. We can also envision generalized approaches that try to solve intra- and inter-document challenges simultaneously (for instance by using content hashes). Proposers are free to tackle any of the above, either singly, or in combination.

What we’re sure of is that a) this is a problem that many have thought about for much longer than we have, b) that this is a grand challenge that many need solved, and c) this is a perfect opportunity to bring these twin forces together.

## Considerations

The best strategies may have some of the following properties:

*   They are conceptually and architecturally simple.
*   They are built with an eye towards the future. What is likely to remain constant over time? Can we imagine the same approach working 100 years from now? (A good question is: What has remained relatively stable in the past?)
*   They are able to be implemented now-- they don’t depend on new technologies or standards yet to come.
*   They acknowledge that because of the inherent instability of web content, anchors can never be known for certain, and we may take different actions based on how confident we are.
*   They outline how we fail gracefully when we cannot reattach anchors.
*   New anchors can be determined solely from information available on the document to which they refer.
*   They are not expensive to compute on a per instance basis.
*   Queries to see whether annotations exist for a given anchor would not require excessive bandwidth or complex multipart negotiations w/ remote services. (Simple, short / fast queries are ok).
*   They contemplate the diversity of text content and formats, including the lowest common denominator problem-- in other words some pages are highly structured (and that structure can be traversed to efficiently rediscover things that have moved), but some pages are not.

## Corpus of data / Examples

Here is a [spreadsheet that includes **three tabs**][54] with examples of each of the three classes of problems: many versions, many formats and many copies.

## Suggested Reading List

*   [ Robust Intra-Document Locations ][55] (Phelps / Wilensky) 
*   [ Linked-Data Aware URI Schemes for Referencing Text Fragments ][56] (Hellmann, et al) 
*   [ Robust annotation positioning in Digital documents ][57] (Brush, et al -- Also see patent [US 7747943][58]) 
*   [ Post-mortem on EPUB3 Spec for Canonical Fragment Identifiers ][59] (McCoy) 
*   [ A debate on EPUB3 Canonical Fragment Identifiers ][60] (@fakebaldur) 
*   [ Using CSS Selectors as Fragment Identifiers ][61] (St. Laurent) 
*   [ Fragment Identifiers for Plain Text Files ][62] (Wilde and Baschnagel) 
*   [ NY Times Emphasis Project ][53] (Donohoe) 
*   [ Robust Web Content Extraction ][72] (Kowalkiewicz, et al) 
*   [ Content Permanence via Versioning and Fingerprinting ][63] (Simonson, et al) 
*   [ A Content-based Approach for Discovering Missing Anchor Text for Web Search ][64] (Yi and Allan) 
*   [ The Heart of Connection - Hypermedia Unified by Transclusion ][65] (Nelson) 
*    Referential Integrity of Links in Open Hypermedia Systems (Davis)  
*   [ HTTP Extensions for a Content Addressable Web ][66] (Chapweske) 
*   [ On the resemblance and containment of documents ][67] (Broder) 
*   [ Copy Detection Mechanisms for Digital Documents ][68] (Brin) 
*   [ Shingleprinting code for estimating document similarity ][69] 
*   [ Finding Similar Things Quickly ][70] (Manasse) 
*   [ Heavy Metal Umlaut animation contest ][71] (Baio)
*   [ Purple Numbers ][73] (Engelbart)

 []: http://hypothes.is
 [2]: http://hypothes.is/index.html
 [3]: http://hypothes.is/what.html
 [4]: http://hypothes.is/who.html
 [5]: http://hypothes.is/press.html
 [6]: http://hypothes.is/faq.html
 [7]: http://hypothes.is/principles.html
 [8]: http://hypothes.is/workshop.html
 [9]: http://hypothes.is/contribute.html
 [10]: http://hypothes.is/contact.html
 [11]: http://blog.hypothes.is
 [12]: http://hypothes.is/images/advisors/rob-sanderson_184x124.jpg
 [13]: http://www.linkedin.com/pub/robert-sanderson/1/172/5a6
 [14]: http://hypothes.is/images/paolo_ciccarese.png
 [15]: http://www.hcklab.org/paolo-ciccarese-cv.html
 [16]: http://hypothes.is/images/peter_brantley.png
 [17]: http://www.linkedin.com/in/naypinya
 [18]: http://hypothes.is/images/simon_st_laurent.png
 [19]: http://radar.oreilly.com/simonstl
 [20]: http://twitter.com/azaroth42
 [21]: http://twitter.com/paolociccarese
 [22]: http://twitter.com/naypinya
 [23]: http://archive.org/bookserver
 [24]: http://idpf.org/
 [25]: http://twitter.com/simonstl
 [26]: http://hypothes.is/images/michael_donohoe.png
 [27]: http://hypothes.is#
 [28]: http://hypothes.is/images/norm_walsh.png
 [29]: http://hypothes.is/images/liza_daly.png
 [30]: http://hypothes.is/images/keith_fahlgren.png
 [31]: http://donohoe.io/
 [32]: http://twitter.com/donohoe
 [33]: http://norman.walsh.name/
 [34]: http://www.linkedin.com/in/lizadaly
 [35]: http://twitter.com/liza
 [36]: http://kfahlgren.com/
 [37]: http://twitter.com/abdelaze
 [38]: http://safaribooksonline.com
 [39]: http://idpf.org
 [40]: http://docbook.sourceforge.net/
 [41]: http://code.google.com/p/openpub/wiki
 [42]: http://oreilly.com
 [43]: http://hypothes.is/images/brendan_dahl.png
 [44]: http://hypothes.is/images/baldur_bjarnason.png
 [45]: http://www.baldurbjarnason.com/
 [46]: http://hypothes.is/images/markus_gylling.png
 [47]: http://se.linkedin.com/pub/markus-gylling/6/127/b10
 [48]: http://hypothes.is/images/johnathan_rees.png
 [49]: http://mumble.net/~jar/
 [50]: http://twitter.com/fakebaldur
 [51]: http://www.linkedin.com/pub/brendan-dahl/33/57b/b71
 [52]: http://twitter.com/jar346
 [53]: http://open.blogs.nytimes.com/2011/01/11/emphasis-update-and-source/
 [54]: https://docs.google.com/spreadsheet/ccc?key=0Am32b0H2bOCCdGw4UVI5V0dSdUctWWxpZHMtRTdQRnc
 [55]: http://www9.org/w9cdrom/312/312.html
 [56]: http://svn.aksw.org/papers/2012/NIF/EKAW_short_paper/public.pdf
 [57]: http://dl.acm.org/citation.cfm?id=365117
 [58]: http://www.google.com/patents/US7747943?printsec=abstract#v=onepage&q&f=false
 [59]: http://www.niso.org/apps/group_public/download.php/8087/annotations-recap-sf-10-26-2011.pdf
 [60]: http://keepstream.com/fakebaldur/a-debate-on-epub3-canonical-fragment-identifiers
 [61]: http://simonstl.com/articles/cssFragID.html
 [62]: http://dret.net/netdret/docs/wilde-ht2005-textfrag.pdf
 [63]: ftp://ftp.cse.buffalo.edu/users/azhang/disc/disc01/cd1/out/papers/hypertext/p226-simonson.pdf
 [64]: http://maroo.cs.umass.edu/pub/web/getpdf.php?id=907
 [65]: http://dl.acm.org/citation.cfm?id=208353
 [66]: http://lists.w3.org/Archives/Public/www-talk/2001NovDec/0090.html
 [67]: http://apotheca.hpl.hp.com/ftp/pub/compaq/SRC/publications/broder/positano-final-wpnums.pdf
 [68]: http://ilpubs.stanford.edu:8090/112/1/1995-43.pdf
 [69]: http://research.microsoft.com/en-us/downloads/4e0d0535-ff4c-4259-99fa-ab34f3f57d67/default.aspx
 [70]: http://web.archive.org/web/20090308021122/http://research.microsoft.com/en-us/projects/PageTurner/similarity.htm
 [71]: http://en.wikipedia.org/wiki/Wikipedia:Wikipedia_Signpost/2005-06-27/Animation_contest
 [72]: http://www.ra.ethz.ch/CDstore/www2006/devel-www2006.ecs.soton.ac.uk/programme/files/pdf/p91.pdf
 [73]: https://en.wikipedia.org/wiki/Purple_Numbers