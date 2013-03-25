To provide a smooth transition and promote the use of Hypothesis by users and developers, Hypothesis should allow the import of annotations stored on other services and in other formats.

# Import or Federation?
Their are two ways to allow users to access their past annotations made on other services:

* Import: All annotations are downloaded from the original service, are matched against the various documents, and stored in the Hypothesis annotation store.

* Federation: The annotations somehow remain on the original service's servers.

## Hypothesis User Annotations
It seems Federation would require repeated 'fuzzy matching' every time the user loads the page, leading to unnecessary delays. For users of Hypothesis, importing all their annotations seems like the best solution.

## Annotations by Non-Hypothesis Users
Their are a number of websites - e.g. EverNote, DocumentCloud - providing annotation services that allow API access to public annotations to users. It would be useful for Hypothesis users if they had the option to view annotations made with other annotation services. The question is: Do we import public annotations, or do we retrieve them each time? Again, importing the annotations to the hypothesis database and format seems to be the best solution. 

### Format conversion
First of all, to keep track of the automatic importation of the annotations, the following fields could be added:
* original_host: domainname of the service
* auto_added = true

The username has to be converted to prevent clashes with the Hypothesis username's. A possible solution is to append the usual '@host.domain:port' to the original username.

A new AnnotationID - in case one was already present in the original annotation format - should be created, to prevent collisions with Hypothesis. The original ID could be stored in:
* original_id

# Export
To be consistent, we should allow users to export their annotations to other services as well. 

# Client or Server side implementation?
Importing annotations made by a user currently logged in on their Hypothesis account should be imported using Javascript in the browser, to stick with the [unhosted](https://unhosted.org/) philosophy. 

Importing annotations made by other users in general though, only needs to happen occasionally, say every day. It is not entirely clear whether this should happen on the client or server. 

SERVER:
* To minimize huge traffic from the browser, and minimize the ability of users to import millions of annotations, writing a server script might be more advantageous.

CLIENT:   
* To prevent duplication of code, a special import session could be run in the browser on an authenticated computer

Thoughts on this are welcome...