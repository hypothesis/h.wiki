Hypothesis lets you annotate the Web. So if something has a URL, and you can see it in your browser, Hypothesis will let you annotate it. But some things work even better if we knows just a little bit more about what you are annotating. 

For example, imagine you are annotating the second page of a [New York Times](http://nytimes.com) article.  You probably want to see your annotation when you are looking at the article later as a single page, right? Or perhaps you've annotated the HTML for a [PLOS One](http://www.plosone.org/) article. Wouldn't you like to see those annotations when you are looking at the PDF version of the same article? If annotations were *only* associated with the URL you happened to be looking at in your browser then the scenarios above would not work, because the documents being annotated all have different URLs.

Fortunately, there are some simple, widely adopted techniques publishers can use to make their content work well in these annotation scenarios. If you are a Web publisher and would like your website to work well with Hypothesis the instructions below are for you. It's important to note that these best practices aren't just for Hypothesis, they are supported by major search engines like Google and Bing, social media sites like Facebook and Pinterest, as well as scholarship tools like Mendeley and Zotero. So you won't be just getting your site's content to work well with Hypothesis--you will be making it fit into the Web better.

Canonical Links 
---------------

To simplify the job of Web crawlers, and to give publishers more control over how their content shows up in search results the major search engines support <em>canonical links</em>. 

```html
<link rel="canonical" href="http://www.nytimes.com/2013/05/21/opinion/brooks-what-our-words-tell-us.html">
```

Alternate Links
---------------

```html
<link rel="alternate" type="application/pdf" href="http://peerj.com/articles/1.pdf">
```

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