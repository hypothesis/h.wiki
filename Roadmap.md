### Unified DB release Done
-	Unify live and reserved username db

### Candidate release (0.0.6) - Done, Jan 9, 2013
- Flash messages (#233)
- Static asset build script (#161)
- Finish registration form flow (#159)
- Separate detail and bucket views (#162)
- slide over ([issue](https://github.com/hypothesis/h/issues/150), [mockup, click off of sidebar and then back onto summary view to see](http://jtremback.github.com/fakebarDos/build-cea4d78/index.html))
- Drag / resize sidebar frame (Done 11/25/2012)
- replies (Done)
- Markdown (Done 11/15/2012)

### Extension release (0.1) - CURRENT / IN DEVELOPMENT
- Chrome extension ([issue](https://github.com/hypothesis/h/issues/43), [wiki](https://github.com/hypothesis/h/wiki/Browser-extension))
- Improve documentation
- Personal annotations ([wiki](visibility), [mockup- click on "reply" control in annotation and then "public" dropdown in upper right corner](http://jtremback.github.com/fakebarDos/build-cea4d78/index.html) This mockup depicts a superset of the behavior. For this release, it will not have the group selection)
- Delete and modify / edit annotations ([issue](https://github.com/hypothesis/h/issues/213), [wiki](https://github.com/hypothesis/h/wiki/Deletion-and-Editing), [mockups](http://jtremback.github.com/fakebarDos/build-82150b4/index.html))
- Link to an annotation ([wiki](https://github.com/hypothesis/h/wiki/Linking-to-an-annotation), [mockup of standalone annotation](http://jtremback.github.com/standalone/build-a8213d8/index.html), [mockup of source site in frame](http://jtremback.github.com/hypotheFrame/build-7881d1e/index.html))
- Fuzzy Anchoring ([wiki](fuzzy-anchoring))
- New alpha page 
- Kill slide-over ([issue 466](https://github.com/hypothesis/h/issues/466))
- Improve Auth/login/Reg process
- Fix broken navigation arrows ([issue 435](https://github.com/hypothesis/h/issues/435))
- Delete private annotation bug “Sorry something went wrong with the annotation store”.  ([issue 472](https://github.com/hypothesis/h/issues/472))
- Expose all features in annotation menu (reply/edit/delete) if space available. ([issue 476](https://github.com/hypothesis/h/issues/476)) 
- Edit button should say “Save” not “Edit” ([issue 478](https://github.com/hypothesis/h/issues/478))
- 404 bug when user exposes link to a private annotation. ([issue 477](https://github.com/hypothesis/h/issues/477))
- Two annotation bug ([issue 328](https://github.com/hypothesis/h/issues/328))



### MVP release 
- Simple new user tour / help tips ([issue 469](https://github.com/hypothesis/h/issues/469))
- [Basic Tagging](https://docs.google.com/document/d/1hdoxJZMxf2MCwT5IwuHvrkJ3s9qXCvtJx6oEP4QB5IE/edit?usp=sharing)
- [Control Bar](https://docs.google.com/document/d/1meXJaS1OdkrvC4-veCE4w5o9O9pP0tHO-7PsIzHTCt0/edit?usp=sharing) (to support new features like always on highlights, etc)
- [Always-on Highlights](https://docs.google.com/document/d/12dqspVLnvrLSBt0-YchjsEPt7F_84C5VeT3cMh7ebjM/edit?usp=sharing)
- [Search / Filters](https://docs.google.com/document/d/1mLxjZWAd-G35_DagYv9RcpMBoXUnoXBSQjZh8eodbJQ/edit?usp=sharing) 
- User streams
- Python store wrapper improvements / completion 
- [Highlighting Mode for researchers v1](https://docs.google.com/document/d/1QSKY_Lc5et4F0pwu0d4AttxIME_E4rjaCHzuwQIgiyc/edit?usp=sharing)
- [Unattached/unanchored annotations](https://docs.google.com/document/d/1KG6AoTPzI4_r3K996ggqR18qi_jdoogBjLpU9ytDEjQ/edit?usp=sharing)
- Notifications of new annotations - click to load (simplified realtime)
- Architecture / infrastructure work
    - Interframe communication
        - Being able to target an iFrame for use with [Epub.js](https://github.com/fchasen/epub.js) and others. 
        - Listening mode 
    - Exception handling (rollbar, etc)
    - Unit/functional testing 
    - Auth out of the sidebar see the app.net hackathon branch.


### Post MVP release 
- Selectable store of annotations in extension
- PDF support ([wiki](PDF))
- Collapsing threads ([issue](https://github.com/hypothesis/h/issues/188), [mockup, scroll to see](http://jtremback.github.com/fakebarUno/build-e7f7897/index.html))
- My annotations view ([mockup, click on clock icon in control bar](http://jtremback.github.com/fakebarUno/build-5f087a3/index.html))
- Views and sorts ([frontend](https://github.com/jtremback/h/tree/view-sort-bar))
- Embedded annotations([early version](http://hypothes.is/blog/embedded-annotations))
- User documentation (need to do user testing before I can write this properly. -Jehan)
- Favoriting [hover any annotation and click on the star icon to favorite the annotation](http://jtremback.github.com/fakebarDos/build-82150b4/index.html)
- Simple anti-spam controls
- [Groups](https://docs.google.com/document/d/17HDaujAt5P9o5x2Yinr8jL_tZS_3Zd36VBYbpPz-bkM/edit?usp=sharing) ([issue 495](https://github.com/hypothesis/h/issues/495)) 
- [Social views](https://docs.google.com/document/d/1bXRjm7rL8xlwsb-kXiRfxSeB8qLShSzmG1MP6cB7JI8/edit?usp=sharing)
- Direct linking V2 
- Link-only view (i.e. others can see an annotation only if they have the link).
- Alerts / notifications (via email-- replies, follows, new annotations, etc.)
- Following & other social features
- Login with Twitter and Oauth
- Feedback system
- Research frameworks that may help with logging data to assist in feedback systems.
- Profiles
- RSS 
- Upvote / downvote moderation
- Website (features around hypothes.is website)
- Reference external ontologies
- Author identification. 
- Realtime updating
- Clickable Hashtags
- Hypothesis.js packaging
- Hightlighting Mode V2 Support for an Amazon Kindle like Popular Highlights 
- Heatmap V2 (doc overview)
- Quotation autocomplete
- Approach to associating an author of a document w/ an annotation account
    - “Resolve” capability by document authors
- FF extension
- Readers packed w/ extension
    - pdf.js
    - epub.js
    - readium.js
- Wiki-style annotations
- Print-friendly view of (my) annotations on a page.
- Link-only annotation view ([issue 492](https://github.com/hypothesis/h/issues/492))
- Experiment w/ sticky-note style UI in certain circumstances?
- Heatmap vs. Document Map option. 
- Allow the ability to scroll the sidebar and have it navigate the page. 
- “Click for more” - collapsing replies above or below a certain point to focus in a particular area.  
- Lock sidebar out (“pin” it).  Squeeze DOM.  This could be located in the Control Bar. ([issue 491](https://github.com/hypothesis/h/issues/491))
- Logging out in one tab doesn’t log out of all tabs. ([issue 475](https://github.com/hypothesis/h/issues/475))


### Live & offline release
- Live updating of annotations, without requiring a reload/refresh of page. If new annotations are created somewhere else, the interface automatically updates.
- Offline annotations

### Group features
-	Group administrator
-	Ability to select visibility of groups when annotating ([mockup- click on "reply" control in annotation and then "public" dropdown in upper right corner](http://jtremback.github.com/fakebarDos/build-cea4d78/index.html))

### Accessibility features
- Review markup to ensure accessibility via screenreaders, etc.
- Increased text size support for reduced vision

### Advanced editing features
- Annotations of annotations
- Annotations without selectors (top-level annotations)
- WYSIWYG editor ([discourse](https://github.com/discourse/discourse/blob/master/app/assets/javascripts/external/Markdown.Editor.js))
- Annotations that suggest changes to the source
- Search
- Tagging
- Wiki-style annotations / Collaborative authorship ([issue](https://github.com/hypothesis/h/issues/300))

###  Moderation features
-	Flags ([hover over anyone but woah2, click downward arrow for flag menu](http://jtremback.github.com/fakebarDos/build-82150b4/index.html))
-	Two factor auth
-	Upvotes / downvotes

###  Meta-moderation features
-	Meta-moderation matching ([wiki](https://github.com/hypothesis/h/wiki/Matching-Metamoderators))
-	Meta-moderation activity stream ([needs work](http://jtremback.github.com/actStreamMock/build-1327dbf/index.html))

###  Social features
- Following
- Stored searches

###  Embedded features
-	Features targeted at supporting the embedding of h. 

###  Mobile features
- Features targeting mobile functionality

###  Archiving features
- Integrate w/ the Internet Archive to archive a web page anytime it's annotated.