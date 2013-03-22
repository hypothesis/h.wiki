There are use cases when users want to use multiple instances of Hypothes.is.
(Either simultaneously, or separately.)

It would be great to support this.

## Current situation

Currently, the user can fetch bookmarklets from any number of h installations, and put them on the bookmark panel. Clicking a bookmarklet will bring up h from the given back-end.

## Immediate future 

When the extension will be ready, we will have ... what?

## Future directions

### Approach A): multiple sign-in

We could allow users to log in to separate back-ends (from the same client) simultaneously. (Like an e-mail user agent being connected to separate IMAP servers at once.) When loading annotations for a page, all back-ends could be queried.

When making new annotations, user could select where to save it.

Constraint: this approach requires all simultaneously accessed back-ends to to use the same protocol and (by extension) the same code. Ideally, we would like to make it possible for any community to run their own for of Hypothes.is (backend, frontend, whatever.)

### Approach B): true multi-client

We could also make it possible to load the client code from different back-ends. (This would eliminate the need to use the same code everywhere.) For example, the extension could make it possible to create separate buttons on the browser UI for loading the h client-side code from several backends. This method does not inherently supports simultaneous usage of multiple back-ends on the same page; it only makes it possible to easily load different instances at different times / on different pages. However, there is nothing stopping us for using this approach together with approach A).

### Approach C): fork-the-extension

We could also side-step the constraint of approach A) by making it making it easy to fork the extension, too, so that if anyone wants to run a different client-side code, he can easily create his own version of the extension for that, which can live peacefully alongside ours, in the same browser. This way, our version of the extension would not need to care about this.
