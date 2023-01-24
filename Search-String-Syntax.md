By default most searches allow words to be in any order and still match, e.g. "mastering blocks ruby" would match "Mastering Ruby blocks." It's advisable to leave out filler words like "is" and "in" in your searches.

To match a string exactly, begin (and optionally end) with a single quote. Double quotes are used to define link text, but single quotes will trigger an exact match (case-insensitive). So `[%](!g 'mastering blocks ruby')` would probably return no results. This applies to Pinboard, DuckDuckGo, browser history and bookmarks, etc.

In any search type, you can make just parts of the search string require exact phrase matching by surrounding the sections in angle brackets. Using the above example, `ruby <blocks master>` would fail to match, but `ruby <mastering blocks>` would match.
