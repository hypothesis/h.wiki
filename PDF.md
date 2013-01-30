For PDF support, [PDF.js](https://github.com/mozilla/pdf.js) is assumed.

# Current Status

The annotator has previously loaded and functioned (somewhat) on previous versions of FF leveraging pdf.js

# Future Work

## Major Issues

### Not loading on FF17

Needs investigation.

### Support for PDF in Chrome

Bundle PDF.js?

### Pages are rendered on-demand, meaning annotations outside the viewport often fail to anchor.

After some spelunking, it appears a 'pagechange' event is fired when the page changes. (See [the source](https://github.com/mozilla/pdf.js/blob/master/web/viewer.js#L339))

### Selecting text not working properly when kerning is tight

(See pdf.js https://github.com/mozilla/pdf.js/issues/1883)

### Usability.  

Getting PDFs to render in the browser instead of downloading to disk