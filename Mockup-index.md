###fakebarDos
Built with markup of the app from around halloween, this is even higher fidelity and will be used to finalize design for the personal research release

Edit and Delete functionality
* http://jtremback.github.com/fakebarDos/build-82150b4/index.html

More full featured vis. display
* http://jtremback.github.com/fakebarDos/build-cea4d78/index.html

Here it is with a visibility selector and the ability to reply, favorite, share, and flag annotations
* http://jtremback.github.com/fakebarDos/build-9c21b00/index.html

###Threadcollapsing
This shows a possible way for us to fit deep threading into the limited space in our sidebar. Threads that are above or below the viewport have their indentation collapsed, and no longer take up space.

Here is a basic view to prove how it works.
* http://jtremback.github.com/fakebarUno/build-bde7f2c/index.html

Here is an intermediate version that does not work quite right
* http://jtremback.github.com/fakebarUno/build-e7f7897-A/index.html

Here is a more finalized version that collapses by level, still needs refinement
* http://jtremback.github.com/fakebarUno/build-e7f7897/index.html


***

### FakeBar Uno
This mockup allows for easy development of designs relating to the sidebar, without having to get into the actual repo. Right now it shows the current state of the sidebar design, plus a new slideover effect for the detail view and heatmap pointers. Coming soon: Different format for bucket items, deep threading collapsing. 

* http://jtremback.github.com/fakebarUno/build-f053650/index.html 

Here is a mockup of the "my history" view. This view shows all of the current user's annotations, ordered by recency.

* http://jtremback.github.com/fakebarUno/build-5f087a3/index.html

Here are the new toolbar controls, they are shown in full when the user hovers them.

* http://jtremback.github.com/fakebarUno/build-a5b7892/index.html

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

## Realistic Late-stage Designs
These were made with the semi-finalized markup and visual style. They expand upon the basic sidebar interface to round out the interface and make it a complete app.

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

##Early Concepts
These were crafted by Jehan upon his joining the team and reflect blue sky imagining of what the interface could be, instead of the fine-tuning of later iterations. A slight inset blue shadow indicates a clickable area. The JS is not great, and you will need to refresh to "reverse your path" through the mockup.

### Early Concept A
This concept uses a basic heatmap and bucket view, but injects the annotation detail right into the source page, below the source quotation. The aggressiveness and immediacy of this approach is striking- it takes full control of the source and changes it directly. No confining annotations to the edge of the screen like unwanted houseguests, they are put front and center as equal parts of the annotated document. There are also possibilities of maybe displaying bucket view horizontally instead of vertically- the heatmap would stretch vertically along the side as it does now, with a bucket unfolding across the center of the document, scrolling side-to-side with a swipe.

* http://jtremback.github.com/Early-Layouts/build_a-385bc3e/index.html

***

###Early Concept B
This is the current approach being taken. The heatmap is vertical along the side, and slides out upon click of a pointer to display a bucket view where summaries of annotations can be found. Upon click on one of the summaries, its detail view is exposed in a slide-over pane. Although this concept breaks little new ground (it's reddit on the side of your screen), it may prove to have been the best approach because of it's simplicity and familiarity.

* http://jtremback.github.com/Early-Layouts/build_b-385bc3e/index.html

***

###Early Concept C
This concept starts to get at the "annotations all the way down" metaphor. It is the simplest one, with the least moving parts. No detail view, full annotations can be expanded all the way inside the bucket view. Each annotation also has a heatmap, whereupon annotations of it can be referenced. Upon clicking a heatmap pointer, the new bucket opens. Good idea, may have usability problems.

* http://jtremback.github.com/Early-Layouts/build_c-385bc3e/index.html

***

###Early Concept D
This is a refinement of C, and deals with some of the usability issues by adding the detail view back in. Upon click of a heatmap pointer, the bucket view is shown, like normal. Clicking on a summary, things get advanced. The detail view is moved to the other side of the heatmap, allowing the heatmap to now reference annotations on the annotation in the detail view. Clicking on one of these moves that annotation into the detail position, with it's annotations on the heatmap. This is the most simple and zen-like of the concepts. An annotation on an annotation is given the exact same consideration as an annotation on source material. Some issues around display of many layered annotations, and navigation through the interface remain. An interesting feature of this interface is that visually it favors longer annotated posts over rapid-fire back and forth discussion. Is this good or bad? Not sure.

* http://jtremback.github.com/Early-Layouts/build_d-385bc3e/index.html

***

## Sidebar Development:
This was based on early concept B, which is the concept we chose to focus on. It captures the early design process that went into the perfection of the sidebar as it is now. Much of the work was in structuring the markup, so look under the hood!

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

##Axure Mockups
These were made using Axure, an absolute positioning web mockup tool. What they lack in detail and realism they make up for in sheer number.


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