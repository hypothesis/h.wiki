**Description:** Groups are ways of organizing people along both along certain topics, such as politics or physics, as well as along institutional or personal lines, such as all the people in the INFO202 class at Berkeley or the Hypothes.is team. 

**Rationale:** One of the most requested features.

_Note: Items labeled with “(V2)” are meant for version 2 of groups, and not required for minimum functionality._

**Where groups will be exposed:**
* Admin interface (this may be only avail. on the site for now?)
    * Create Group
    * Members
    * Gaining members:
        * Invite new members
            * Admins send invitations to those they want in the group.
            * Members accept invitations
        * (V2) Subscription. (Joining groups)
            * Like Reddit, members can subscribe or request to join a group from the group page.
            * In some groups, they require the approval of an administrator. 
    * Making a member an administrator
    * Banning a member. 
    * Edit group settings (change public/private)
    * Edit Group profile
    * Delete a group???
    * (V2) Create a custom group ontology for tagging.
* Creating/editing annotation 
    * Designating / changing groups
* View annotations
    * See the group
* Search
    * Search by group
* Group Profile
    * See members?  Up to how many people?  1000s?
    * See recent annotations.
* Stream
    * Stream of annotations on various documents by group members

**Types of groups (permissions models):**
* Public groups.
* Private groups.
    * Users can’t make posts to the group public.
    * Post are visible only inside the group.
* (V2) Moderated Public Groups.
    * Admins decide what get’s made public.
       *I.E. Posts must be approved by a moderator.
           * Workflow:
               * A post can be sent back by a moderator with comments for revision.
               * If it is approved, it is made public and posted to the group.
               * If it is not approved, group affiliation is removed, but the user can still make it a public annotation.
    * Users decide what get’s made public (private annotation is default).
* (V2) Sub-Groups:
    * Sub-groups are groups within groups. 
    * For example, Bob's TDO group could have multiple sub-groups all across the campuses using the group. Annotations made by a section at Berkeley would be visible higher up the group tree. The top-level group would be able to see all annotations. 

**Key features:**
* Social Views
* (V2) Group Admin (deleting members, moderating annotations, group stats, more...)
* (V2) Modes
* (V2) Clustering:
    * Admins can add (curate) public annotations to groups if the are relevant. 
    * For example: Bob wants to have a Professors group where each of the profs teaching the book handpick the "best" annotations from their class.

**Questions:** 
_Does deleting a group delete the annotations made by that group?_
_Can admins impose their own rules/kick out members?_
_Can admins delete an annotation or only remove the group affiliation from it?_
_What is core group functionality? What is version 2 group functionality?_
_How do we set the interface into “group” mode?  What exactly does that mean?_
_Can you submit an annotation to multiple groups at once? (not at first? later?)_
_Can groups be hosted externally in private stores? Should there be a path? (Such h/group or google/group)_


## Mockups
**Creating a Group:**

![Select My Groups from username menu.](filesystem:https://docs.google.com/persistent/docs/documents/17HDaujAt5P9o5x2Yinr8jL_tZS_3Zd36VBYbpPz-bkM/image/1KqxSaxoZQ6fB-quSY0xUSn1MWoBqRloNRXYD)
Notes: User Selects My Groups from the Username menu and is taken to the My Groups page. 

**My Groups:**

![My groups.](filesystem:https://docs.google.com/persistent/docs/documents/17HDaujAt5P9o5x2Yinr8jL_tZS_3Zd36VBYbpPz-bkM/image/1V7NjuZkgPa5Fy8B82MNaWK5g2_R4nTyWxxw9)

Notes: the “My Groups” page allows people to manage, edit, leave, and create groups. To create a group our user will click “Create Group.”

**Group Creation:**

![Group Creation](filesystem:https://docs.google.com/persistent/docs/documents/17HDaujAt5P9o5x2Yinr8jL_tZS_3Zd36VBYbpPz-bkM/image/1tqTteK18-Ie6VA3nVjTwYvkOm_AIiqnYiaac)

Notes: Groups can be created in the sidebar as well as in the main site. The group creation page is very similar to the group editing page. Here admins set the parameters of the group: private vs. public, etc.

**Groups In Annotations:**

![Groups on annotation card.](filesystem:https://docs.google.com/persistent/docs/documents/17HDaujAt5P9o5x2Yinr8jL_tZS_3Zd36VBYbpPz-bkM/image/1hhkDu860c6jPDb_9UHebAWJIsbRLNXA4XGTr)

Notes: The group is indicated on the annotation card. Clicking on the group name takes you the the group profile page.

**Group Profiles:**

![Group Profiles](filesystem:https://docs.google.com/persistent/docs/documents/17HDaujAt5P9o5x2Yinr8jL_tZS_3Zd36VBYbpPz-bkM/image/1N9UvbkH2XwK_CbXi-jxuA9U0zq2h2Oq8j54P)

Notes: Clicking on the group name in an annotation for example activates a slide-over with group description, joining information, members, and group stream.


**Social Views:**

![Social View](https://lh4.googleusercontent.com/0QQpHT6-fuS-1LMI1Q3w5p8zl3JSewiZasvH1yoiT-91jbZia8DeJDcLFtAEHD5ipn9udzIYudKyZ4iXdNToSQh9E03880I2EUC6NeVkgyZN1Owf2cRmrkje)

Notes: This drop down menu does a couple of things. Currently, it is in “All” mode. All annotations made will be public and viewable to all. Additionally, annotations shown in the interface are public as well. If one were to select “h/books,” the annotations displayed in the sidebar would be from h/books and new annotations made while in that mode would be posted to h/books. 

**New annotations with modes:**

![New annotations with modes](https://lh4.googleusercontent.com/N58iUFCJLFc-uE6frtJpaVYGTH1WMGASmo1MpjveyhTdPKyjbTW-WCrim7Hw6Fo-RjXW7_XxpunSubSgO0TPtEQrFeuHPQfSFL-wBX-X0kmEyau3kypAFi1_kA)

Notes: The mode changes what new annotations default to in terms of visibility. Whether annotations made to the group h/ux also show up in public/all depends on the group’s settings.

**Group Management:**
TODO
Notes: This is the admin interface for managing a group and it’s community/annotations if you are a group administrator.