Our Chrome extension version number includes the number of commits since the last stable release (as of this writing that's `v0.3.2`). The browser extension version will be something like: `0.3.2.2027`

If you're curious about what's happened between the last tag and `master` (because you're trying to debug an extension you've generated) here's a useful command:

```bash
$ git rev-list v0.3.2...master --oneline --reverse | nl | tail -r
  2027	b0ed4a4 Test elasticsearch filters and tokenizers
```
So, the last bit of code that your extension could have includes is from that commit.

You can grab just that line by tossing `grep` on to the end of the earlier line and add `-A5` for a bit more context:
```bash
$ git rev-list v0.3.2...master --oneline --reverse | nl | tail -r | grep -A5 2027
  2027	b0ed4a4 Test elasticsearch filters and tokenizers
  2026	5b059b3 Overhaul URI analysis
  2025	1290a39 Distinguish brand color from error color
  2024	1bac174 Redirect logged in users straight through login
  2023	be23d3c Break out client configuration into a Bundle
  2022	c46aac5 Activate redirect to stream
```

Some of that looks extension related. Most of it looks server related. In either case, it can be useful context when debugging. :tada: 