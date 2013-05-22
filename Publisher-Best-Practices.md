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

Structured Metadata
-------------------

Related Material
----------------

* Google Scholar - [Inclusion Guidelines for Webmasters](http://www.google.com/intl/en/scholar/inclusion.html#indexing)
* Facebook - [Open Graph Protocol](https://developers.facebook.com/docs/opengraph/)
* Pinterest - [Rich Pins](http://developers.pinterest.com/rich_pins/)
* Mendeley - [Information for Publishers](http://www.mendeley.com/import/information-for-publishers/)
* Zotero - [Exposing Your Metadata](https://www.zotero.org/support/dev/exposing_metadata)