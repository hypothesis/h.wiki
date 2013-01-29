Views and sorts allow the user to control which range of annotations they see and how those annotations are prioritized in relation to each other.

##Views
Views allow the user to select the range of annotations that will be visible in the sidebar. Right now the concept is for them to be selectable with a set of tabs at the top of the sidebar.

Here is an implementation of these tabs, although they don't really do anything here. https://github.com/jtremback/h/tree/view-sort-bar

###Page
This will show all the annotations on the current page. It is good for getting an overview and seeing the best, latest etc on the page as a whole. The only time this changes is when new annotations are created, as it displays all annotations on the page. 
###Screen
Formerly known as the "dynamic bucket", this view shows only the annotations currently within the viewport. As the user scrolls, annotations that leave the viewport disappear from the sidebar, while annotations coming into the viewport replace them.
###Tab
Formerly known as the "bucket", this view shows annotations that correspond to the heatmap tab currently selected. They currently do not change when the user scrolls, but when the user clicks on a different bucket.

##Sorts
The sorts are different ways to rank annotations against each other. Right now the concept is for these to be selectable from a dropdown menu next to the view tabs.

###Best
This a ranking of the annotations based on their score in the reputation system. As no rep system is currently implemented this sort is not yet possible.

###Hot ("Fresh")
This ranking is the same as the one above, with a modifier based on time since posting.

###Controversial
This takes into account the sum of the positive and negative ratings of an annotation in the reputation system, as well as the ratio between them. The goal is to prioritize annotations over which there is a lot of debate.  

###Newest
Newer annotations are higher up, with no regard to the annotations scores.

###Oldest
Older annotations are higher up, with no regard to the annotations scores.

###Active
Similar to "newest" but also takes into account the posting times of replies to annotations. This way, annotations with discussions that are still going are nearer to the top.