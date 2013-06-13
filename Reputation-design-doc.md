## Goals

* Let high quality be more visible - emerge, thus improving user experience.
* Stimulate engagement.
* Reward annotators.
* Fight abuse. 

# About this document

This document is on the what, not the how.  We do not focus on how precisely the reputation system will work: rather, we focus on what are the main elements of the system, and on its expected inputs and outputs.  Once the general structure is in place, we can then evolve and fine-tune the algorithms on the basis of our understanding, and of data coming from the system.
# Ingredients

We describe here the main constituents of the system, and of the reputation system, from a design point of view.  This will answer to the question of “what to build now”.

Annotations

Annotations are the basic object.  There are two kinds of annotations:

    External annotations, which annotate an external document (typically a web page).  These contain location information on what they annotate, including:

        URL of the page they annotate

        Text context of the page, as an anchor to specify the location.

    Internal annotations, which annotate another annotation.  These contain:

        An identifier (or URL) of the annotation they annotate

        Either a flag indicating that these are replies or comments to the whole annotation, and thus, are anchored to the whole of it and can be displayed at the end, or again a text context for anchoring to an internal part of the annotation.


Thus, at least the following information will be stored with an annotation:

    Internal or external anchor URL

    Flag on whether the annotation refers to the whole content

    Text context to anchor

    User who wrote the annotation

    Timestamp for the annotation

    Full edit history of the annotation (sequence of (user, text, timestamp) for the various edits.  This is very useful in case a user posts e.g. spam links in an annotation, then removes them, then re-adds them, etc.  We need to be able to reconstruct the state of an annotation at any time, to be able to know what was seen by each moderator / commenter.


User activity log

It may be very useful to keep a log of the activity of each user.  This log can be later mined to detect abuse patterns.  A simple format (timestamp, user, action_details) would probably suffice.
Notifications

Notifications are one of the main mechanisms for generating discussion and engagement, but also for fighting vandalism and driving the feedback that is used in the reputation system.

There are various kinds of notifications; ideally, users should be able to specify which they want to receive.

    When another user annotates a page they have also annotated (“follow this page”).

    When another user annotates their annotation, or a descendant of it (“be notified of replies”).

    When another user of interest does something (“follow another user”).

    When activity happens on a topic of interest (stored searches).  

Initially, we should probably use a default of Yes for getting notifications on 1 and 2 above, at least initially.

There are two types of notifications:

    Individual. The notification email should contain all or a significant portion of the new content (probably with links disabled to prevent phishing), and a link that takes directly to it in hypothes.is.

    Digest.  These point to a (dynamically generated) page where the full details are available.  Stored searches, for instance, use this type of notification by default.  


The notification mechanism can also be used to ask for feedback about annotations that we think the user could review.

Feedback
Annotation feedback

Users can comment on annotations, producing other annotations, as noted above.  In addition, they can do various feedback actions:

    Vote the annotation up or down.  This is a vote on the relevance of the annotation.

    Flag as spam, providing an additional reason. 

Feedback can be solicited, for instance from users who edited the same page, or similar page.
User feedback

Users can also leave feedback on other users.  This can be done implicitly by following a user (see above), and also, explicitly via a button “I endorse this user”.  We have to make clear that endorsing a user entails sharing some of the responsibility for the actions taken by the user.
Ranking

When a user looks at a piece of content (be it a page or an annotation), we need to have a slider that controls how many annotations to display.  There can be many settings, but we need at least three:  

    No annotations

    As many as they fit (i.e., don’t dilute the content to display all annotations)

    All of them. 

Having this ranking creates an implicit strong desire to achieve reputation, since the rank of an annotation (how prominently it is displayed) will depend both on the rank of its author, and on the rank of the content.

Privileges and Badges

As ranking is for content, privileges are for users.  The idea is that users with more reputation are able to do more.  We expect to refine the list of possible actions in the future, as the needs arises, but some ideas are as follows:

    When users annotate, they can include links in some kind of syntax, such as www.example.com.  However, if the user is below a given level of accomplishment, the links appear as text without hyperlink, as in www.example.com .  This prevents link spam from newcomers.  This is called linkification privilege.

Badges:

    Count how many endorsements from valid users (we can label users as spammers, and remove their endorsements from the count)

    Count how many annotations

    Count how many upvotes (again from valid users)

Each user should have a list of badges, and a list of icons pointing to privileges, that are visible by all other users.  This is reminiscent of the Stack Overflow badges.

Note that in addition to these explicit privileges and badges, the rank of the annotations by the user, and the influence of their upvotes, will be prime motivations.
Reputation System

The reputation system will be responsible for some outputs, specifically:

    Generate a rank for any annotation.  The rank may depend both on the reputation of the author, the upvotes of the content, etc etc.  A simple call to the reputation system should be able to return a rank for every annotation, so that if you compare sibling annotations, you can decide to easily filter them according to rank.

    Generate a rank for any user.  This is used internally to give privileges to users.

    Classify users as valid/invalid so we can count upvotes and endorsements properly.

    Provide yes/no validation for each class of privilege (so far, linkification).  

    For any annotation, the reputation system should be able to provide a degree of need for feedback on it, and a list of users who could provide feedback, each with its own rank, so we can decide how many solicitations for feedback to send. 



