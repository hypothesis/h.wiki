It is important to make a distinction between Hypothesis the (storage) service, and Hypothesis the software. Hypothesis the software would benefit from having multiple storage options that it could use, including: 

* Hypothes.is / Hpt.is
* Hypothesis compatible servers (based on the [Annotator-Store project](https://github.com/okfn/annotator/wiki/Store-Plugin))
* Local Storage

An interface should be created that allows the Hypothesis software to talk to the storage medium of choice.

# Local Storage
An interface for Local Storage benefits from the latest HTML 5 file system technologies. Furthermore, services like [PouchDB](http://pouchdb.com/) facilitate the storage of JSON objects. 

Although the Local Store would obviously support annotation storage, it could also provide access to a local documents library. As all documents are viewed in the browser using HTML, Javascript and libraries like PDF.JS, this would provide a uniquely safe and sandboxed document environment for users of anonymizing services like Tor.