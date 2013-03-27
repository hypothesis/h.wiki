Activists worldwide would benefit significantly from collaborative annotation. Documents they edit, however, can often not be hosted on public servers, and therefore lack URIs. 

There are several ways to assist users in staying anonymous. 

* Hypothesis should work well as an [unhosted](https://unhosted.org/) web application, and should work well in anonymizing browsers like [Tor](https://www.torproject.org/), relying only on web technologies in a sandboxed browser environment

* To enable users to collaboratively annotate document that are not centrally accessible by URI, document information should be stored in each annotation, including:

  * Magnet URI
  * a 'context' around the quoted text that is  long enough to uniquely identify the document. Further tests should determine the length of these pre/postfixes - possibly 100 words each (~600 chars)? This pre/postfix approach is already discussed in [Fuzzy Anchoring](https://github.com/hypothesis/h/wiki/Fuzzy-Anchoring), although Fuzzy Anchoring requires shorter pre/postfixes.

* To that end, Hypothesis should support client-side, sandboxed access to user documents - in addition to annotations - e.g. using new HTML5 file system features or client-side database libraries like [PouchDB](http://pouchdb.com/) - see [Local Storage (TODO)](#) for more information

* To allow collaborative annotation, annotations have to be shared between users. This could be achieved by:

  * Storing annotations on a central server - anonomity would not be an issue if the user is using Tor

  * Pushing annotations through the network using social network libraries like [pump.io](http://pump.io/) - this would be necessary if the content of (e.g. private) annotations itself is sensitive regardless of the identity of the 'messenger'. Some activists might only want to share annotations within a limited group of trusted peers. 