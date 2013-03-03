For PDF support, [PDF.js](https://github.com/mozilla/pdf.js) is assumed.

# Current Status

The annotator has previously loaded and functioned (somewhat) on FF leveraging pdf.js

# Future Work

## Major Issues

### Not loading on Firefox

Firefox 19 includes pdf.js support, but h doesn't seem to be viewable. 

Tracking as [Issue #286](https://github.com/hypothesis/h/issues/286)

### Support for PDF in Chrome

Bundle PDF.js?  Support native Chrome PDF renderer?

### Package pdf.js together with h.

Support for launching h. together with a pdf w/o having extension installed.

### Pages are rendered on-demand, meaning annotations outside the viewport often fail to anchor.

After some spelunking, it appears a 'pagechange' event is fired when the page changes. (See [the source](https://github.com/mozilla/pdf.js/blob/master/web/viewer.js#L339)) 

Tracking as [Issue #89](https://github.com/hypothesis/h/issues/89)

### Selecting text not working properly when kerning is tight

(See pdf.js https://github.com/mozilla/pdf.js/issues/1883)

### Usability.  

Getting PDFs to render in the browser instead of downloading to disk