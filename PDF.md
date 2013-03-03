Given the prevalence of PDF in scholarship on the Web it would be very useful for hypothesis to support the  annotation of PDFs. For PDF support [pdf.js](https://github.com/mozilla/pdf.js) is assumed, since it adds the PDF text to the DOM, where it can be found by the annotator. The annotator has previously loaded and functioned (somewhat) on FF using the pdf.js plugin. However there are several issues for getting comprehensive PDF support. This page is here to tie the various issues together, and provide a view of what is planned for PDF support in h.

### Existing Issues

* Firefox 19 includes pdf.js support, but the annotator isn't visible. Tracking as [Issue #286](https://github.com/hypothesis/h/issues/286)
* Support for PDF in other browsers. Should we bundle PDF.js in h to be delivered to browsers that don't have pdf.js? Should h support the native Chrome PDF renderer?
* Pages are rendered on-demand, meaning annotations outside the viewport often fail to anchor. Tracking as [Issue #89](https://github.com/hypothesis/h/issues/89)
* Selecting text not working properly when kerning is tight (See pdf.js https://github.com/mozilla/pdf.js/issues/1883)
* Usability: getting PDFs to render in the browser instead of downloading to disk.

