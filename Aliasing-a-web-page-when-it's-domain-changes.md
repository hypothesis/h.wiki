From time to time a website may change it's domain structure for example moving from `m.example.com` to `www.example.com` or similar. In these cases the annotations created on pages hosted on this domain will no longer appear.

To fix this we can tell the annotation server that the two domains are equivalent.

The approach is to create an annotation with manually crafted document metadata, mentioning both the old and the new URI for this document. From then onward, annotator-store will retrieve annotations for both these URIs whenever annotations for either of them are requested. To insert such an equivalence:

```bash
curl -X POST https://hypothes.is/api/annotations -H "Cookie:session=1234sessionID" -H "Content-type:application/json" -d '{"document":{"link":[{"href":"http://old_url","type":"moved_permanently_from"},{"href":"http://new_url","type":"moved_permanently_to"}]},"permissions":{"delete":["acct:username@hypothes.is"]}}
```