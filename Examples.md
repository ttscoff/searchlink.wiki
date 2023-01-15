Here's a list of sample links.

    * A search for specified text: [Marked](!g "Marked mac app").
    * A simple software search for [Fantastical](!s).
    * A simple google search [neat neat neat](!g)
    * A Last.fm track search [neat neat neat](!lsong "The Damned Neat Neat Neat") (with specified search terms)
    * Mac app store search: [Marked on the MAS](!mas "Marked")
    * Mac App Store search [Marked direct](!masd "Marked") with direct dev site link.
    * iTunes app search: [Boost 2](!itu)
    * iTunes search, direct dev site link: [Boost direct](!itud "Boost 2")
    * This search: [](!mas "Omnifocus") will have its link text filled in with the title of the first result.
    * This is a wikipedia entry for [Sid Vicious](!wiki)
    * This will put the definition of [ambiguous](!def) in the title field of a link to the dictionary entry.
    * iTunes Artist search: [BRMC](!iart "Black Rebel Motorcycle Club")
    * Site specific search: [Keybindings](!brettterpstra.com "Keybinding Madness")
    * [ttscoff](!@t) and [ttscoff](!@f)

When SearchLink is run on the above block of text, it outputs:

    * A search for specified text: [Marked][1].
    * A simple software search for [Fantastical][2].
    * A simple google search [neat neat neat][3]
    * A Last.fm track search [neat neat neat][4] (with specified search terms)
    * Mac app store search: [Marked on the MAS][5]
    * Mac App Store search [Marked direct][1] with direct dev site link.
    * iTunes app search: [Boost 2][6]
    * iTunes search, direct dev site link: [Boost direct][6]
    * This search: [Omnifocus][7] will have its link text filled in with the title of the first result.
    * This is a wikipedia entry for [Sid Vicious][8]
    * This will put the definition of [ambiguous][9] in the title field of a link to the dictionary entry.
    * iTunes Artist search: [BRMC][10]
    * Site specific search: [Keybindings][11]
    * [twitter.com/ttscoff][12] and [facebook.com/ttscoff][13]

    [1]: http://markedapp.com/ "Marked - smart tools for smart writers"
    [2]: http://flexibits.com/ "Flexibits | Fantastical | Meet your Mac&#39;s new calendar."
    [3]: http://www.youtube.com/watch?v=4JeDxJkAorU "The Damned Neat Neat Neat - YouTube"
    [4]: http://www.last.fm/music/The+Damned/_/Neat+Neat+Neat "Neat Neat Neat by The Damned"
    [5]: https://itunes.apple.com/us/app/marked/id448925439?mt=12&uo=4&partnerId=30&siteID=vRL5rYo4h5A "Marked"
    [6]: https://itunes.apple.com/us/app/boost-2/id333191476?mt=8&uo=4&partnerId=30&siteID=vRL5rYo4h5A "Boost 2"
    [7]: https://itunes.apple.com/us/app/omnifocus-2/id867299399?mt=12&uo=4&at=10l4tL&ct=blog "OmniFocus"
    [8]: http://en.wikipedia.org/wiki/Sid_Vicious "Sid Vicious"
    [9]: http://dictionary.reference.com/browse/ambiguous "open to or having several possible meanings or interpretations; equivocal: an   ambiguous answer. 2. Linguistics. (of an expression) exhibiting constructional ..."
    [10]: https://itunes.apple.com/us/artist/black-rebel-motorcycle-club/id624658?uo=4 "Black Rebel Motorcycle Club"
    [11]: http://brettterpstra.com/keybinding-madness/ "KeyBinding madness - Brett Terpstra"
    [12]: https://twitter.com/ttscoff
    [13]: https://www.facebook.com/ttscoff

(See the [rendered output here](https://gist.github.com/3900130))

### Single-line searches

These searches are meant to be selected as a single line and passed to SearchLink.

- Defaults to DuckDuckGo

   Star Trek TNG The Measure of a Man
- Assumes a site-specific search

    !imdb.com Filth movie ++t
- Custom search replacement, force validate and debug (will fail)

    !btt markdown barf ++dv
- Mac App Store search, link only

    !mas AmpKit!!
- iTunes artist search, Markdown reference link

    !iart the cramps:

Note that it uses reference style linking by default. Duplicate results are culled and their marker repeated as needed, and it will begin numbering after the highest numbered reference located in the passed text. If you run it with only one `(!arg)` link in the selection, it will automatically switch to inline linking. See the [configuration section](#configuration) if you want to always force inline linking.
