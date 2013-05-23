Hypothesis lets you annotate the Web. So if something has a URL, and you can see it in your browser, Hypothesis will let you annotate it. But some things work even better if we know just a little bit more about what you are annotating. 

For example, imagine you are annotating the second page of a [New York Times](http://nytimes.com) article.  You probably want to see your annotation when you are looking at the article later as a single page, right? Or perhaps you've annotated the HTML for a [PLOS One](http://www.plosone.org/) article. Wouldn't you like to see those annotations when you are looking at the PDF version of the same article? If annotations were *only* associated with the URL you happened to be looking at in your browser then the scenarios above would not work, because the documents being annotated all have different URLs.

Fortunately, there are some simple, widely adopted techniques publishers can use to make their content work well in these annotation scenarios. If you are a Web publisher and would like your website to work well with Hypothesis the instructions below are for you. It's important to note that these best practices aren't just for Hypothesis, they are supported by major search engines like Google and Bing, social media sites like Facebook and Pinterest, as well as scholarship tools like Mendeley and Zotero. So you won't be just getting your site's content to work well with Hypothesis--you will be making it fit into the Web better.

Canonical Links 
---------------

To simplify the job of Web crawlers, and to give publishers more control over how their content shows up in search results, the major search engines support <em>canonical links</em>. Google [introduced](http://support.google.com/webmasters/bin/answer.py?hl=en&answer=139394) the canonical link, standardized it as  [RFC 6596](http://tools.ietf.org/html/rfc6596), and now it is used widely on the Web to indicate the preferred version of a Web resource. This can be handy for Search Engine Optimization when the number of links to a page significantly changes its rank in search results, and where there is a preferred URL for a resource, which you want search results to link to. 

As an example take a look at the HTML for page 2 of [this](http://arstechnica.com/information-technology/2013/05/native-level-performance-on-the-web-a-brief-examination-of-asm-js/2]) ArsTechnica article. Do you see how it contains this `<link>` element?

```html
<head>
...
<link rel="canonical" href="http://arstechnica.com/information-technology/2013/05/native-level-performance-on-the-web-a-brief-examination-of-asm-js/" />
...
</head>
```

So canonical links are good for SEO, but they're also good for Hypothesis, since they allow us to cluster your annotations, and let you see them appropriately based on whatever view of the resource you happen to be looking at in your browser.

Alternate Links
---------------

Alternate links are defined part of [HTML](http://www.w3.org/TR/html5/links.html#rel-alternate), and allow you to indicate when a Web resource is available in another representation at another URL. Alternate links have been used for years by the blogging community to indicate when there is an RSS or Atom feed associated with a Website. They are also useful in situations where you would like to let clients know that a PDF view of a Web page is available, as in the HTML for [this PeerJ article](http://peerj.com/articles/1) which contains this link.

```html
<link rel="alternate" type="application/pdf" href="http://peerj.com/articles/1.pdf">
```

Alternate links are hints to the client about related resources they might be interested, and are generally a good thing. They are especially important to Hypothesis, since if we know that a HTML and PDF representation are for the same thing, we can show you annotations of one in the context of the other.

Structured Metadata
-------------------

```html
<head>
<meta name="citation_publisher" content="Public Library of Science"/>
<meta name="citation_title" content="Neural Substrate of Cold-Seeking Behavior in Endotoxin Shock"/>
<meta name="citation_journal_title" content="PLOS ONE" />
<meta name="citation_author" content="Maria C Almeida"/>
<meta name="citation_author" content="Alexandre A Steiner"/>
<meta name="citation_author" content="Luiz G S Branco"/>
<meta name="citation_author" content="Andrej A Romanovsky"/>
<meta name="citation_doi" content="10.1371/journal.pone.0000001"/>
<meta name="citation_date" content="2006/12/20"/>
<meta name="citation_pdf_url" content="http://dx.plos.org/10.1371/journal.pone.0000001.pdf" />
<meta name="citation_issn" content="1932-6203"/>
<meta name="citation_issue" content="1"/>
<meta name="citation_volume" content="1"/>
</head>
```


Related Material
----------------

* Google Scholar - [Inclusion Guidelines for Webmasters](http://www.google.com/intl/en/scholar/inclusion.html#indexing)
* Facebook - [Open Graph Protocol](https://developers.facebook.com/docs/opengraph/)
* Pinterest - [Rich Pins](http://developers.pinterest.com/rich_pins/)
* Mendeley - [Information for Publishers](http://www.mendeley.com/import/information-for-publishers/)
* Zotero - [Exposing Your Metadata](https://www.zotero.org/support/dev/exposing_metadata)