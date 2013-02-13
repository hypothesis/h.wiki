The functionality originally held within the the bookmarklet should also be packaged as an extension for popular browser types (Chrome and FF initially, then Safari and IE, perhaps others as appropriate).

The extension will allow a number of important characteristics and features.
- That the code for the sidebar need not be redownloaded each time its deployed (slow!) but might be much more quickly injected into the DOM of intended pages.
- That the application can signal when there are annotations on a page, and how many, without the user having to actively deploy the sidebar.
- That the user can specify the behavior of the application per their preferences.

We imagine a **_Browser Icon_**-- a [page action](http://goo.gl/5qgRY) icon located within the address bar of the browser (similar to the way [flashblock](https://chrome.google.com/webstore/detail/flashblock/gofhjkjmkpinhpoiabjplobcaignabnl) works) that will reflect the status of the extension with respect to the page.


#Extension Listening States
There are three primary states:


##1) **_Sleeping_**

Sleeping is when the extension is technically enabled but the sidebar is not injected into the DOM and the application is not registering the URLs visited and requesting annotation counts.  The icon should visibly reflect this dormant state.  (Shown as a greyed out speech bubble, [here](http://imgur.com/a/Upon4#VEjn9) at the extreme upper left)   There is no communication that happens to a remote server in this state-- (including code updates?)

This is what the _Browser Icon_ looks like in the _Sleeping_ state:
[[images/sleeping-icon.jpg]]


##2) **_Listening_**

When the extension is in listening mode, it will make a request to the annotation store each time a new URL is visited to request the total annotation count for that page.  That number will then be reflected in the speech bubble icon (like [this](http://imgur.com/a/Upon4#2ZrdQ))

This is what the _Browser Icon_ looks like in the _Listening_ state:
[[images/listening-icon.jpg]]


##3) **_Active_**

When the extension is in active mode, the sidebar will be deployed on the page (i.e. injected into the page DOM).  Currently we do not imagine that the icon in the address bar changes visibly from the Listening state above-- however, it may make sense to have a slight change to reflect this.  When the extension is subsequently taken out of active state, then the sidebar should be removed.

This is what the _Browser Icon_ looks like in the _Active_ state:
[[images/active-icon.jpg]]


#Switching Between States
It is beneficial for the user to be able to tell when a page has annotations on it. However, to do this, it is necessary for the extension to send URLs visited back to our server. Some users may prefer to disable this, either temporarily or as the standard mode, here are a few suggested approaches to allow users to switch between these states.

##Scheme 1
[[images/extension-state-scheme-1.jpg]]
---
New tabs start _Listening_ -click icon-> _Active_ -click icon-> _Sleeping_ -click icon-> back to _Listening_

Option in _Settings Menu_ to start new tabs Sleeping.

Alternately, the control in the _Settings Menu_ could switch all open tabs between _Sleeping_ and _Listening_


##Scheme 2
[[images/extension-state-scheme-2.jpg]]
---
New tabs start _Listening_ -click icon-> _Active_ -click icon-> _Browser Icon Menu_ drops down from icon allowing user to select _Listening_ or _Sleeping_ -click-> back to Active

New tabs start _Sleeping_ or _Listening_ depending on which option the user last selected in the _Browser Icon Menu_ referenced above.

Alternately, the control in the _Browser Icon Menu_ could switch all open tabs between _Sleeping_ and _Listening_


##Scheme 3
[[images/extension-state-scheme-3.jpg]]
---
Option in _Settings Menu_ switches between

New tabs start _Listening_ -click icon-> _Active_ -click icon-> back to _Listening_

and

New tabs start _Sleeping_ -click icon-> _Active_ -click icon-> back to _Sleeping_

Alternately, the control in the _Settings Menu_ could switch all open tabs between _Sleeping_ and _Listening_


##Scheme 4
[[images/extension-state-scheme-4.jpg]]
---
_Browser Icon Menu_ drops down from icon on double click allowing user to switch between
New tabs start _Listening_ -click icon-> _Active_ -click icon-> back to _Listening_

and

New tabs start _Sleeping_ -click icon-> _Active_ -click icon-> back to _Sleeping_

Alternately, the control in the _Browser Icon Menu_ could switch all open tabs between _Sleeping_ and _Listening_

##Scheme 5
[[images/extension-state-scheme-5.jpg]]
---
Click on _Browser Icon_ switches between _Listening_ and _Active_. There is no _Sleeping_ mode. If the user wants the privacy, they can switch into an incognito tab, or uninstall h.

#Settings Menu
Obviously, there will be settings that are not accessible from the surface of the interface. These will tend to be "global" settings that apply to the functioning of the extension as a whole and settings that we do not anticipate the user changing often, because it would be a waste of space and complexity to display these controls more prominently. For example, several of the schemes for extension state control above reference the "settings menu". We need to decide where this menu will go and whether there will be multiple settings menus for different settings. 

##**_Toolbar Menu_**
[[images/h-interface-menu.jpg]]
---
This menu drops down from the upper right of the toolbar, inside the sidebar interface. Currently, it allows the user to sign out and shows the annotation store that the extension is connected to. This menu could contain binary settings, or there could be a "Settings" link in this that opens up a panel inside the sidebar holding the controls for several different settings. This link could also go directly to the _In-Browser Menu_


##**_In-Browser Menu_**
[[images/in-browser-menu.jpg]]
---
Extensions on Chrome and Firefox are able to have a settings menu that is accessible inside of the browser's interface for installing, uninstalling and disabling extensions. This is naturally less accessible, but may(!) have the advantage that users are accustomed to looking for settings there.


##**_Browser Icon Menu_**
[[images/browser-icon-menu.jpg]]
---
This could be a menu that drops down from the extension icon in the browser on a double click. It might be better for this to contain settings that are binary and less involved, because of the space constraints.


#Configurability
The extension should (without deploying the sidebar) allow the selection of backend store that the extension directs sign in requests to, and that annotation read/write requests are performed against.  Initially we imagine only a single store at a time, eventually, one might imagine adding many stores and being able to toggle them on/off (perhaps in the sidebar pull down menu) for read/write, allowing a user to pull from multiple stores for any given page.