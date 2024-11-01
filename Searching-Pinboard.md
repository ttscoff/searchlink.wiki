If you use the [Pinboard](https://pinboard.in) bookmarking service (see below for linkding searching), you can easily grab links you've already bookmarked using the `!pb` search type. This makes it easy to gather known links yourself, as you find them, and then easily use them in your writing.

To use this, you need your Pinboard API key, which you can find [on your settings page](https://pinboard.in/settings/password). Add it to `~/.config/searchlink/config.yaml` like:

    pinboard_api_key: 'ttscoff:XXXXXXXXXXXXXXXX'

To query your pinboard bookmarks, just use `!pb QUERY_STRING`. Query string can be any number of words, the bookmark with the most matching words will be selected.

The title and description of your links will be scored against your search terms, and the most recent bookmark with the highest score will be returned. The order of words in the query doesn't matter, punctuation and casing is ignored. If a bookmark contains _most_ of the words in the query, it will be returned. Exact string matches are scored highest, and matches in title are scored higher than matches in description.

    [%](!pb ruby facets swell) => [rubyworks/facets: Ruby Facets](https://github.com/rubyworks/facets)

You can force the Pinboard search to do an exact string match (ignoring capitalization and punctuation) within the title and description by beginning the search string with a double single quote:

    [%](!pb ''ruby facets)

Because bookmarks are sorted by date, you can easily get a recently-added bookmark with a single word, as long as it's the most recent bookmark to contain that word. So if you knew you'd just saved a page on "strftime formatting," you could simply run `!pb strftime` to grab that link and title.

### Linkding

As of 2.3.73 SearchLink can also search [linkding](https://linkding.link/) servers. You need to add configuration options for:

```yaml
linkding_server: https://YOUR_SERVER
linkding_api_key: XXXXX
```

You can get your API key at `YOURSERVER/settings/integrations`.

Once set up, you can use it just like Pinboard, but with `!ld` (or `ding`) as the search shortcut.
