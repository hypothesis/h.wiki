The functionality originally held within the the bookmarklet should also be packaged as an extension for popular browser types (Chrome and FF initially, then Safari and IE, perhaps others as appropriate).

The extension will allow a number of important characteristics and features.
- That the code for the sidebar need not be redownloaded each time its deployed (slow!) but might be much more quickly injected into the DOM of intended pages.
- That the application can signal when there are annotations on a page, and how many, without the user having to actively deploy the sidebar.
- That the user can specify the behavior of the application per their preferences.

We imagine an icon--a [page action](http://goo.gl/5qgRY) icon located within the address bar of the browser (similar to the way [flashblock](https://chrome.google.com/webstore/detail/flashblock/gofhjkjmkpinhpoiabjplobcaignabnl) works) that will reflect the status of the extension with respect to the page.

###Extension Listening States
There are three primary states:
1) Sleeping
2) Listening
3) Active

1) Sleeping

Sleeping is when the extension is technically enabled but the sidebar is not injected into the DOM and the application is not registering the URLs visited and requesting annotation counts.  The icon should visibly reflect this dormant state.  (Shown as a greyed out speech bubble, [here](http://imgur.com/a/Upon4#VEjn9) at the extreme upper left)   There is no communication that happens to a remote server in this state-- (including code updates?)

2) Listening

When the extension is in listening mode, it will make a request to the annotation store each time a new URL is visited to request the total annotation count for that page.  That number will then be reflected in the speech bubble icon (like [this](http://imgur.com/a/Upon4#2ZrdQ))

3) Active

When the extension is in active mode, the sidebar will be deployed on the page (i.e. injected into the page DOM).  Currently we do not imagine that the icon in the address bar changes visibly from the Listening state above-- however, it may make sense to have a slight change to reflect this.  When the extension is subsequently taken out of active state, then the sidebar should be removed.

###Switching Between States
It is beneficial for the user to be able to tell when a page has annotations on it. However, to do this, it is necessary for the extension to send URLs visited back to our server. Some users may prefer to disable this, so we should come up with a few different ways to allow users to switch between these states.

#####Option 1
New tabs start Listening - _click icon_ -> Active - _click icon_ -> Sleeping - _click icon_ -> back to Listening

Option in settings menu to start new tabs Sleeping.

#####Option 2
New tabs start Listening - _click icon_ -> Active - _click icon_ -> Menu drops down from icon allowing user to select Listening or Sleeping - _click icon_ -> back to Active

New tabs start Sleeping or Listening depending on which option the user last selected in the icon dropdown referenced above.

#####Option 3
Option in settings menu switches between

New tabs start Listening - _click icon_ -> Active - _click icon_ -> back to Listening

and

New tabs start Sleeping - _click icon_ -> Active - _click icon_ -> back to Sleeping

#####Option 4
Menu drops down from icon on double click allowing user to switch between

New tabs start Listening - _click icon_ -> Active - _click icon_ -> back to Listening

and

New tabs start Sleeping - _click icon_ -> Active - _click icon_ -> back to Sleeping


### Configurability

The extension should (without deploying the sidebar) allow the selection of backend store that the extension directs sign in requests to, and that annotation read/write requests are performed against.  Initially we imagine only a single store at a time, eventually, one might imagine adding many stores and being able to toggle them on/off (perhaps in the sidebar pull down menu) for read/write, allowing a user to pull from multiple stores for any given page.


 