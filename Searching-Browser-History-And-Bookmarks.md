The `!h` search will comb through your browser history and bookmarks for a matching title. Supported browsers are Chrome, Safari, Firefox, Edge, and Brave.

You can define which browsers/types are searched in the config:

```yaml
history_types:
- chrome_history
- chrome_bookmarks
- safari_bookmarks
- safari_history
- firefox_bookmarks
- firefox_history
- edge_bookmarks
- edge_history
- brave_bookmarks
- brave_history
```

Whichever searches appear in that list in config will all be searched when running a `!h` search. Remove any you never want to search (i.e. browsers you don't use).

You can specify exactly what to search as part of the command by following it with a letter for a specific browser (e.g. 's' for Safari) and an 'h' (history), 'b' (bookmarks), or both. For example, to search just Chrome bookmarks, I would use `!hcb oracle code repositories`. To search both Firefox history and bookmarks, I would use `!hfhb`.

Here's a video about browser history, bookmarks, and Pinboard searching:

[![Browser history and Pinboard searching](http://img.youtube.com/vi/miMYFVUtg-Y/0.jpg)](http://www.youtube.com/watch?v=miMYFVUtg-Y "Browser history and Pinboard searching")