# Overview

The identity model used by Hypothes.is is a crucial design decision and comes with many considerations. This document attempts to lay out the current plans, proposals, implementations and future directions for the Hypothes.is identity model.

A critical consideration for reputation-based systems is the availability of 'cheap pseudonyms'. While email addresses are not trivial to get, it's relatively simple to obtain several from various services. Therefore, it may make sense to tie usernames to an even scarcer resource. Two factor authentication via SMS is one widely deployed approach, which limits usernames based on the scarcity of telephone numbers, and more specifically mobile devices that support SMS. Since obtaining another telephone number often requires a separate contract with a commercial entity which creates a substantial barrier against the manufacturing of additional identities purely for the sake of initiating attacks on the reputation system.

Also, checking email addresses against spam blacklists might provide additional insight into the likely integrity of users, and could be a factor in terms of how to onboard new users.

# Goals

* Supports pseudonymous names
* It is (at least somewhat) difficult to mint an arbitrary number of names
* Sign-up is as frictionless as is possible, given the other constraints
* Names should not commonly be relinquished and re-used, in order to prevent possible mis-attribution

# Proposals

## Classic username system
This could be done by allowing them to choose a username. To accommodate many users, the namespace must allow at least 15 characters [a-z,A-Z,1-9,_], though potentially more (up to 20 or 30). Usernames should be case insensitive, but case preserving, so that no two users have otherwise identical names.

### Pros

* Users have flexibility to assert their real name, if they so desire, by making their username close enough to their "real" identity that others can discern the connection, or by asserting their real name in a field on their profile. However, they are not bound to do so.
* Users have the opportunity to mint a new name upon sign-up.
* Some users have already reserved a username, under the assumption that usernames will exist.
* The possibility exists for users to control multiple personas or profiles with the same authentication credentials.
* Users might enjoy the opportunity to pick and use a short, memorable username.
* Users could change their stored e-mail address without having to migrate their identity.

### Cons

* Name clashes with other identity providers are possible (e.g., tilgovi on Hypothes.is may or may not be @tilgovi on Twitter).
* Registration requires a step for choosing the username.
* The burden is on Hypothes.is to prevent abuse, via 2-factor authentication or, at the least, e-mail verification (though Mozilla Persona and other social authentication solutions might reduce the need).

## E-mail identity
Have users provide their email address as an identity. In a manner similar to Google groups, e-mail addresses would be hidden to non-members in public listings.

### Pros

* Name clashes are impossible because they are tied to the global domain name system.
* Sign-up can skip the username question
* Sybil attacks are somewhat mitigated by the difficulty of obtaining domain names with functioning e-mail and the conspicuousness of voting rings isolated to a single domain.
* Global e-mail spam prevention efforts might be leveraged to prevent abuse.

### Cons

* It may be possible that most users' primary email addresses are tied to their real world identities. Minting a new pseudonym would require registering a new e-mail address.
* Users might miss having the opportunity to pick and use a short, memorable username.
* The identity system is tied to DNS. While major identity providers can be expected not to re-use or otherwise transfer ownership of an e-mail address, domain names may change hands frequently.

## Some combination of the above
It may be possible to unite the proposals. For example, usernames could be allowed to contain an '@' symbol if and only if the username is identical to the user's email address.

### Pros
* Users get to choose a username
* By defaulting to using the email address as a username, sign-up friction can be reduced

### Cons
* Namespace clashes can still occur (with accounts on other services)