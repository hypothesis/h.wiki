_A chat transcript from May 13 2015 that was meant for the public IRC channel but inadvertently conducted in a private channel_

3:22 PM <judell> so i wrote a post at http://blog.jonudell.net/2015/05/13/farewell-to-bookmarklets/ which is aliased to http://jonudell.net/h/farewell-01.html and http://jonudell.net/h/farewell-02.html  

3:22 PM <judell> am thinking of also putting it on our blog so there's now https://hypothes.is/?p=3880&preview=true 

3:24 PM <judell> which will become https://hypothes.is/blog/farewell-to-bookmarklets

3:25 PM <judell> and the question is a) can i alias to that without touching any wordpress headers?

3:26 PM <judell> and b) if so normally will our current false positive situation thwart that?

3:29 PM <tilgovi> a) yes

3:29 PM <tilgovi> b) no

3:29 PM <tilgovi> b) maybe

3:29 PM <tilgovi> b) depends on what you mean by thwart

3:29 PM <judell> doing the experiment now, we'll see

3:29 PM <tilgovi> you can do it by messing with your blog headers

3:29 PM <tilgovi> rel=alternate or canonical

3:30 PM <tilgovi> point it at the slug URL for it, rather than the ?p=3880 shortlink

3:30 PM <tilgovi> and while you'll suffer from the current false positive situation on our site, your metadata won't be to blame

3:34 PM <judell> it won't have a slug url until i publish, so i guess dhwhly might want to weigh in on if it's right for our blog

3:34 PM <judell> basically i'm trying to work out the rules for doc equivalence

3:34 PM <judell> i gather is https://github.com/hypothesis/h/wiki/Aliasing-a-web-page-when-it's-URL-changes is no longer a thing?

3:36 PM <judell> part of what i want to know (and then document) is whether access to a page's html head is required 

3:37 PM <judell> also the rules around canonical vs alternate

3:37 PM <judell> i need a set of examples that illustrate these things so i understand and can then document and explain

3:38 PM <judell>  /dhwhly/dwhly/

3:41 PM <tilgovi> You're on your own for now, I think until I have some time.

3:41 PM <dwhly> i think it lays out some of our challenges in an interesting way... i'll make a few annotations.  assume they'll stick... hmm.

3:41 PM <judell> that's the right answer! step away from slack, back to the salt mine :-)

3:42 PM <tilgovi> https://github.com/openannotation/annotator-store/blob/master/annotator/document.py#L145

3:42 PM <tilgovi> that should help you if you want to start reading

3:42 PM <judell> tilgovi: thx

3:43 PM <judell> dwhly: do you want that post to actually appear on H? it doesn't have to, your call

3:43 PM <dwhly> sure, i understand... let me read it

3:44 PM <tilgovi> so, when we save a Document (capital d, the ['document'] key of an annotation, as opposed to 'document' the generic term for all the things in Elasticsearch)

3:44 PM <tilgovi> that method gets called

3:44 PM <tilgovi> the result is always a single Document document in Elasticsearch that holds all the links in the alias network

3:45 PM <tilgovi> it's not smart about the meanings of links. alternate, canonical, shortlink, etc... all the same, whatever comes in as a "link" from the document plugin

3:45 PM <judell> that's been my impression: everything in one bucket

3:45 PM <judell> i'm just working out, by experiment, how to put things in the bucket

3:46 PM <tilgovi> when a API search comes in for a URI, we call get_by_uri() to expand the search: https://github.com/openannotation/annotator-store/blob/master/annotator/annotation.py#L123

3:48 PM <tilgovi> but also, since the backend may not yet know about an alias (until an annotation is created) our front-end does its own client-side expansion. It runs an API search for any of the links found in the document in order to load annotations.

3:49 PM <tilgovi> That's where the false positives comes from. The coalescing at Document.save() is all by "term query" meaning exact match. So the network of equivalence is all things which have at least one link that exactly matches another's.

3:49 PM <tilgovi> but

3:49 PM <tilgovi> that expanded set is then the search criteria for the annotation['uri'] field

3:49 PM <tilgovi> and _that_ field is not term queried, it's a match query, with the normalizations I've implemented

3:50 PM <tilgovi> I think we're probably being "too smart"

3:50 PM <judell> oy

3:50 PM <tilgovi> right now we tell Elasticsearch not to index annotation['document'] and we instead do this save and alias business ourselves

3:50 PM <tilgovi> instead, we can tell Elasticsearch to index that field as a nested document

3:51 PM <tilgovi> and then we do a nested query for all annotations whose 'document' key contains a link that matches some URI

3:51 PM <tilgovi> we're not letting Elasticsearch do the hard work for us

3:51 PM <tilgovi> and trying to do it ourselves

3:52 PM <tilgovi> from the client's perspective, we need to distinguish two searches we're doing:

3:52 PM <tilgovi> a) annotations on this(-ish) URI (normalized)

3:52 PM <tilgovi> b) annotations on documents with one of these (non-normalized) URIs

3:53 PM <judell> use case for a) vs b) ?

3:54 PM <tilgovi> a) gets us most things we want -- some robustness against unimportant query strings and trailing slashes and whatnot

3:55 PM <tilgovi> and http vs https

3:55 PM <tilgovi> b) gets us all the nice document equivalence: permalinks, moving links, multiple format equivalences

