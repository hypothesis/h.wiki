### Sidebar Development:
This captures the early design process that went into the perfection of the sidebar as it is now. Much of the work was in structuring the markup, so look under the hood!

* Very Early: http://jtremback.github.com/build1334680520/index.html
* Early Bucket View: http://jtremback.github.com/build1334695056/index.html
* New Editor Style: http://jtremback.github.com/build-54213b0/index.html
* Better Assembled: http://jtremback.github.com/build-627bc6f/index.html
* New style with new stances: http://jtremback.github.com/build-8213ac9/index.html
* Another new style- colored stances: http://jtremback.github.com/build-ec7f13b/index.html
* Final Style: http://jtremback.github.com/build-8fcf5b8/index.html#myAnchor

***

### Many Different Tab Styles
* http://jtremback.github.com/tab-mockups/build-86bea30/index.html

***

### Registration Forms
This captures the flow that should be used for the registration forms. This should allow the user to sign up and or log in and change their profile with a minimum of confusion. Note the use of a copy n paste confirmation code. This is a step that is not usually taken, but it keeps the user in the flow of one sidebar instance.

* Reg forms: http://jtremback.github.com/scratchpad/build-51900a0/index.html

***

### Help Pane
I would honestly really prefer to use multiple pop up windows for this -jehan
* Big Black Help pane: http://jtremback.github.com/Hypothesis-Annotator-UI/build-9bf2136/index.html
* Smaller black help pane and sorting tabs etc: http://jtremback.github.com/Hypothesis-Annotator-UI/build-1fab49f/index.html

***

### Nav Flow Variations
This is an an Axure document with a mockup of a few basic nav flows. You will have to click around a bit to get it to work, could be better annotated
* http://share.axure.com/BFQIQV/

***

### Writer Variations
This is an Axure document with several writer variations layed out on the same page.
* http://share.axure.com/ZSFE2O/

***

### Activity Stream Variations
This document has a huge number of explorations of the activity stream. Take some time to look around. Var1 contains different annotation units, the rest are different compositions.
* http://share.axure.com/IKR15E/

***

### Activity Stream Mockups
Although it seemed like a good idea at the time, I'm really glad we didn't use masonry here!
* Masonry 3 column: http://jtremback.github.com/actStreamMock/build-acb1687/index.html
* Masonry 2 column: http://jtremback.github.com/actStreamMock/build-9077353/index.html
* Stream Sidebuttons: http://jtremback.github.com/actStreamMock/build-4f15445/index.html
* Stream Sidebuttons 2 (linkbutton style): http://jtremback.github.com/actStreamMock/build-ab04a68/index.html
* Stream Sidebuttons 3 (icon only): http://jtremback.github.com/actStreamMock/build-dd3af9b/index.html
* Final layout (as of now): http://jtremback.github.com/actStreamMock/build-1327dbf/index.html

***

### Browser Icon Vars
These are a bunch of different styles of browser icons
* http://imgur.com/a/Upon4#0

***

### Icon Embossing Vars
These are a bunch of different ways of embossing icons
* http://imgur.com/a/bpx2x

***

### Source Page in Frame:
This is one thing that we could do when a user follows a link to an annotation, but doesn't have the extension. The source page is displayed in a frame with a detail view of the annotation in question alongside, displayed in a demi-sidebar.

* http://jtremback.github.com/hypotheFrame/build-7881d1e/index.html

**Pros**
* Replicates look and feel of sidebar
* Design is consistent
* User knows what they'll get when they install, just better

**Cons**
* Scrolling and heatmap is impossible due to XSS restrictions
* This could cause confusion, especially if annotation is far down page

***

### Standalone Annotation:
This is another thing we could do if the user follows a link to an annotation without the extension. The annotation and the source quote are displayed side by side, in a format almost identical to the activity stream.
* http://jtremback.github.com/standalone/build-a8213d8/index.html

**Pros**
* Design is very versatile
* Could be unified with activity stream and printable views, this is really great because it simplifies the interface as a whole
* Clear and does not cause confusion

**Cons**
* Does not emulate the sidebar interface like the other one does
* Source page is a click away, and does not allow side-by-side with annotation detail

***

### FakeBar Uno
This mockup allows for easy development of designs relating to the sidebar, without having to get into the actual repo. Right now it shows the current state of the sidebar design, plus a new slideover effect for the detail view and heatmap pointers. Coming soon: Different format for bucket items, deep threading collapsing,

* http://jtremback.github.com/fakebarUno/build-f053650/index.html 