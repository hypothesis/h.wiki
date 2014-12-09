From time to time a webpage may change its URL, but for the system the new page is not related to the old page so existing annotations will not appear anymore. To fix this we can tell the annotation server that the two URLs are equivalent. The same trick can be used when a page is hosted on different locations, for example a cross-posted blog post.

The approach is to create an annotation with manually crafted document metadata, mentioning both the old and the new URI for this document. From then onward, annotator-store will retrieve annotations for both these URIs whenever annotations for either of them are requested. To insert such an equivalence:

```bash
curl -X POST https://hypothes.is/api/annotations -H "Cookie:session=1234sessionID" -H "Content-type:application/json" -d '{"document":{"link":[{"href":"http://old_url","type":"moved_permanently_from"},{"href":"http://new_url","type":"moved_permanently_to"}]},"permissions":{"delete":["acct:username@hypothes.is"]}}
```