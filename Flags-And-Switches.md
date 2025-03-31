You can override defaults for an entire document by using MultiMarkdown metadata at the top of the document. The following headers can be set in MMD:

* debug
* country\_code
* inline
* prefix\_random
* include\_titles
* remove\_seo
* validate\_links
* complete\_bare
* confirm

These headers are set at the very top of the document (or selection) in the format `key: value`. For example:

    debug: true
    inline: true

Those two lines will turn on debugging and force inline links, regardless of the settings in `~/.config/searchlink/config.yaml`.

Headers set in MMD metadata are global for the document (unless overridden by a flag) and not removed from the output. They will only take effect if they are part of the selection you send to SearchLink, or if SearchLink File is run on an entire document.

You can also modify settings per search with `--flags`. Just include a flag within the parenthesis or at the end of a single line search. Use `--no-[flag]` to turn an option off. The following can be switched per link with `--(no-)key`:

* inline
* include\_titles
* validate\_links
* remove\_seo
* confirm

Values changed by flags are restored after processing each link.

Flags can also be used after custom search engine definitions in the configuration file. Flags in definitions are overridden by flags in the input.
You can use this for applications such as never validating links of a certain type:

    # In ~/.config/searchlink/config.yaml:
    custom_site_searches
        # lowercases the query and never validates
        btt: http://brettterpstra.com/topic/$termd/ --no-validate_links

    !btt markdown => [markdown](http://brettterpstra.com/topic/markdown/)

Shortcuts are available for some flags.

- debug = `d`
- inline = `i`
- include\_titles = `t`
- remove\_seo = `s`
- validate\_links = `v`
- confirm = `c`

Enable options with `++[options]`, disable with `--[options]`. Multiple shorcuts can be grouped together, and both `++` and `--` can be used in the same link. Only the first appearance of a flag is used, repeats are ignored:

    # do a DuckDuckGo search for the link text
    # additional (+) search terms appended to query
    # no link validation and don't remove SEO title elements (--vs)
    # create an inline link with a title (++it)

    [Martha Stewart](!g --v ++it)
    => [Martha Stewart](http://www.marthastewart.com/ "Martha Stewart - Recipes, DIY, Home Decor &amp; Crafts")
