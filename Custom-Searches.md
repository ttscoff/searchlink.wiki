These notes can be found in the [[Configuration]] file
comments, but they're worth mentioning separately.
SearchLink not only searches major engines and specific
sites, but also allows you to extend its options to search
anything you need.

Add Custom Searches to the `custom_site_searches` section of
the [[configuration]] file. These can serve as either
replacement shortcuts or site searches, can handle and
manipulate multiple terms individually, and can accept flags
(see below) on a per-search basis.

If a custom search starts with "http" or "/", it becomes a
simple replacement. Any instance of `$term` is replaced with
a URL-escaped version of your search terms. Use `$term1`,
`$term2`, etc. to replace in sequence from multiple search
terms. If there are no instances of `$term` in the value, it
functions as a simple shortcut.

`$term` followed by a "d" (`$termd`) lowercases the
replacement. Use `$term1d`, `$term2d`, etc. to downcase
sequential replacements (affected individually).

`$term` followed by an "s" (`$terms`) "slugifies" the
replacement, downcasing, removing non-alphanumeric
characters, and replacing spaces with hyphens. `$terms`
turns "Markdown Service Tools" into `markdown-service-tools`
in the replacement.

Long flags (e.g. `--no-validate_links`) can be used after
any url in the custom searches. See [[Flags and Switches]]
for more details.

You can add query parameters to the resulting url by
including `?key=value` arguments separate from a site
search. For example, if your config line is:

    bt:brettterpstra.com ?referrer=searchlink ?utm_source=mastodon

then any resulting site search would have
`?referrer=searchlink&utm_source=mastodon` appended to it. A
`?key=value` argument used in the search term will override
its value in the custom configuration, so if the search for
the previous example was
`!bt keybindings ?referrer=overtired` then the resulting query
string would be `?referrer=overtired&utm_source=mastodon`.

**Examples:**

```yaml
custom_site_searches:
  bt: brettterpstra.com ?referrer=searchlink
  btt: http://brettterpstra.com/$term1d/$term2d
  bts: /search/$term --no-validate_links
  btp: brettterpstra.com projects
  imdb: imdb.com
  ms: macstories.net
  dd: www.leancrew.com
  manc: http://man.cx/$term
  dev: developer.apple.com
  dl: http://markedapp.com/download/Marked.dmg
  lb: letterboxd.com
  sman: ss64.com
  so: stackoverflow.com
  es: https://explainshell.com/explain?cmd=$term
```

To add more complex searches to SearchLink, see [[Plugins]].
