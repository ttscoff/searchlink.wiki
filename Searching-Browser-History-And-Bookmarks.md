The `!h` search will comb through your browser history and bookmarks for a matching title. Supported browsers are Chrome, Safari, Firefox, Zen, Edge, Brave, and Arc.

You can define which browsers/types are searched in the config:

```yaml
history_types:
- chrome_history
- chrome_bookmarks
- safari_bookmarks
- safari_history
- firefox_bookmarks
- firefox_history
- zen_bookmarks
- zen_history
- edge_bookmarks
- edge_history
- brave_bookmarks
- brave_history
- arc_history
- arc_bookmarks
```

Whichever searches appear in that list in config will all be searched when running a `!h` search. Remove any you never want to search (i.e. browsers you don't use).

> SearchLink doesn't add new types to an existing `history_types` list, so if you set up your config before Zen support was added, add `zen_bookmarks` and `zen_history` yourself to include Zen in `!h` searches. The `!hz` searches below work either way.

You can specify exactly what to search as part of the command by following it with a letter for a specific browser and an 'h' (history), 'b' (bookmarks), or both. The browser letters are:

| Letter | Browser |
| -----: | ------- |
|    `s` | Safari  |
|    `c` | Chrome  |
|    `f` | Firefox |
|    `z` | Zen     |
|    `e` | Edge    |
|    `b` | Brave   |
|    `a` | Arc     |

For example, to search just Chrome bookmarks, I would use `!hcb oracle code repositories`. To search both Firefox history and bookmarks, I would use `!hfhb` (or just `!hf`). To search Zen history, use `!hzh`. Multiple browsers can be strung together: `!hshzb` searches Safari history and Zen bookmarks.

### Firefox and Zen profiles

Zen is built on Firefox and stores history and bookmarks the same way. For both browsers, SearchLink reads `profiles.ini` to find the profile you're actually using (the install default), so it works with renamed or non-default profiles. If you have several Firefox installs (e.g. Firefox and Firefox Developer Edition), the one used most recently is searched.

Here's a video about browser history, bookmarks, and Pinboard searching:

[![Browser history and Pinboard searching](http://img.youtube.com/vi/miMYFVUtg-Y/0.jpg)](http://www.youtube.com/watch?v=miMYFVUtg-Y "Browser history and Pinboard searching")
