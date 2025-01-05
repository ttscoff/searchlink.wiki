When you're writing or blogging, it's time consuming to
think about linking as you go. With these formats, you can
basically leave a note about what a certain phrase should be
linked to and keep writing. When you're done, run SearchLink
on the entire selection and all of your "noted" links will
be updated.

You format text to be linked with a familiar Markdown pattern:

    [text to link](!arg "optional search text")

We'll get into `!arg` in a second. The `[text to link]`
portion is just that: the text that will be visible and
linked in the output. `"optional search text"`, if it
exists, will be used as the search query instead of the link
text. If you begin the optional search text with a '+', it
will be appended to the link text for the search (only the
text in square brackets will appear in the final link). If a
portion of the search text is in double quotes, that portion
will be used as the link text.

You can also leave the "text to link" portion empty and the
title of the search result found with the "optional search
text" will be inserted, e.g. `[](!g "Marked 2 app")`
produces `[Marked 2 - smart tools for smart
writers](http://marked2app.com/ "Marked 2 - smarter tools
for smarter writers")`.

(There's a config setting that enables replacing empty
square brackets with the title. To force this, include a %
sign, e.g. `[%](!s marked 2)`.)

Any search that has a link title but no search defined will
automatically default to DuckDuckGo search for the title
text. For example, `[Animal Farm]()` within a block of text
will search Google/DuckDuckGo for "Animal Farm" and create
the link, and running SearchLink with only the words "Animal
Farm" selected will do the same.

If no `[](!xxx)` syntax is found in the text you run
SearchLink on, it will default to a DuckDuckGo search for
the entire selected text, replicating the behavior of the
previous "Auto-link web search" command in the [Markdown
Service
Tools](https://brettterpstra.com/projects/markdown-service-tools/).

For different types of search matching, see [[Search String Syntax]].

## Filling Empty Links

You can also fill empty links using DuckDuckGo searches. If
a search link doesn't have text but has a search query, the
page title of the result is used for the anchored text. If
it doesn't have a link but has text, the text is used for
the query and the link is inserted.

Page titles are only inserted in empty text if
`empty_uses_page_title: true` is in the config file. If the
text of a link is just a percent symbol (`%`), it will force
the use of the page title regardless of this setting,
allowing you to selectively use page titles.

    * Default to DuckDuckGo: [brett terpstra]()
        => [brett terpstra](http://brettterpstra.com/)
    * Default to DuckDuckGo: []("brett terpstra")
        => [Brett Terpstra](http://brettterpstra.com/)
    * Search DuckDuckGo, preserving link text: [me](!g brett terpstra)
        => [me](http://brettterpstra.com/)
    * Macstories search for brett: [](!ms "brett terpstra")
        => [MacStories Interviews: Brett Terpstra - MacStories](http://www.macstories.net/stories/macstories-interviews-brett-terpstra/)
    * TUAW search for brett, using page title: [%](!tuaw "brett terpstra")
        => [Brett Terpstra - TUAW.com](http://www.tuaw.com/editor/brett-terpstra/)

When running it on a full document, you can rest assured that it won't touch links that are already complete or that weren't intended to be searches:

* Complete links are preserved:
    * `[Projects](http://brettterpstra.com/projects/cheaters)`
    * `[Cheaters](/projects/cheaters)`
    * `[Cheaters](projects/cheaters/index.html)`
* Searches that return no results leave the original markup intact

It will ignore any malformed searches, too:

* Empty sets do nothing: `[]()`
* Empty search text does nothing: `[](!g)`

To add markup and title to "bare" urls (urls that aren't in
parenthesis, angle brackets, or after "]: "), add the config
option `complete_bare: true` to your config, or include the
line at the top of a file or selection being processed.

### Multiline Search Syntax

As of version 2.3.81, you can use advanced search in a multiline format. It would look like this:

```markdown
[
Brett Terpstra
!ghu ttscoff
!def dystopia
](!g)
```

The brackets must be on their own lines, and the closing
bracket must be followed by `()`. The parenthesis can
contain a !search or be empty. If they contain a !search, it
will be applied to any line not starting with a !search of
its own. If it's empty, a Google/DuckDuckGo search is
assumed for non-search lines.

Any line starting with a !search will be searched with that
plugin as if it were fed to SearchLink as a
[[Basic Search Format]].

Whitespace and list markers will be preserved, but anything
else on the line will become part of the search. Because
lines are converted to advanced search syntax lines, things
like indentation by 4 spaces (which indicates a code block
and will not be searched) will affect the processing.

```markdown
[
1. Brett Terpstra
    - !ghu ttscoff
2. !def dystopia
]()
```