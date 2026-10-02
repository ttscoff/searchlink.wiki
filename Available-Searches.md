SearchLink uses various API's to provide results for
specific types of queries. These are denoted by an
exclamation mark followed by one of the following keys.

See [[Adding Custom Searches]] for details on expanding your
searches to meet your needs.

You can get a complete list of all available searches,
including any custom searches or [[plugins]] by selecting
just the word "help" and running SearchLink. This will open
a help page in your browser.

**!arguments:**

|         !search | Definition                                                                                                            |
| --------------: | :-------------------------------------------------------------------------------------------------------------------- |
|                 | **Software**                                                                                                          |
|          `!mas` | search Mac App Store                                                                                                  |
|         `!masd` | search Mac App Store, return seller URL                                                                               |
|          `!itu` | search iTunes App Store                                                                                               |
|         `!itud` | search iTunes App Store, return seller URL                                                                            |
|            `!s` | software search using DuckDuckGo                                                                                      |
|                 |
|          `!set` | Setapp app search, optionally append configured affiliate string                                                      |
| `!seti`/`!setb` | Setapp app search, shorten with is.gd or bit.ly                                                                       |
|                 | **General**                                                                                                           |
|            `!g` | first Google result (actually uses DuckDuckGo these days)                                                             |
|          `!ddg` | first DuckDuckGo result                                                                                               |
|            `!z` | DuckDuckGo Zero-Click result, falls back to regular DDG search                                                        |
|           `!yt` | YouTube search                                                                                                        |
|          `!yte` | Create YouTube embed                                                                                                  |
|           `!gh` | Search GitHub or expand a user/repo combination                                                                       |
|         `!gist` | Search GitHub gists                                                                                                   |
|        `!giste` | GitHub Gist embed                                                                                                     |
|           `!so` | StackOverflow search                                                                                                  |
|          `!soa` | StackOverflow Accepted Answer link                                                                                    |
|                 | **Terminology**                                                                                                       |
|         `!wiki` | Wikipedia link (Wikipedia API)                                                                                        |
|          `!def` | Dictionary link (Wordnik)                                                                                             |
|        `!spell` | returns the first spelling suggestion. Also works on multiple words, each spell-checked individually.                 |
|          `!man` | Searches manpage.org and returns the full url (with man section), brief command description as title                  |
|                 | **Files**                                                                                                             |
|         `!file` | Local file search using Spotlight                                                                                     |
|         `!hook` | Hookmark Bookmark Search                                                                                              |
|                 | **Media**                                                                                                             |
|        `!isong` | iTunes song link                                                                                                      |
|         `!iart` | iTunes artist link                                                                                                    |
|         `!ialb` | iTunes album link                                                                                                     |
|         `!ipod` | iTunes podcast link                                                                                                   |
|         `!imov` | iTunes movie link                                                                                                     |
|       `!amsong` | Apple Music song link                                                                                                 |
|      `!amsonge` | Apple Music song embed (iframe)                                                                                       |
|        `!amart` | Apple Music artist link                                                                                               |
|        `!amalb` | Apple Music album link                                                                                                |
|       `!amalbe` | Apple Music album embed (iframe)                                                                                      |
|        `!ampod` | Apple Music podcast link                                                                                              |
|        `!lsong` | Last.fm song link                                                                                                     |
|         `!lart` | Last.fm artist link                                                                                                   |
|         `!tmdb` | The Movie Database link (movie, tv show, or actor)                                                                    |
|        `!tmdba` | The Movie Database actor link                                                                                         |
|        `!tmdbm` | The Movie Database movie link                                                                                         |
|        `!tmdbt` | The Movie Database tv show link                                                                                       |
|                 | **Amazon**                                                                                                            |
|            `!a` | Amazon product search in all categories                                                                               |
|                 | **Site search**                                                                                                       |
|  `!example.com` | any url (no protocol) becomes a site-specific search                                                                  |
|                 | **History and Bookmarks**                                                                                             |
|           `!pb` | Search your Pinboard bookmarks\*. See [[Searching Pinboard]]                                                          |
|            `!h` | Search configured browser History and Bookmarks. See [[Searching Browser History And Bookmarks]].                     |
|          `!hsh` | Safari History Search                                                                                                 |
|          `!hsb` | Safari Bookmark Search                                                                                                |
|          `!hch` | Chrome History Search                                                                                                 |
|          `!hcb` | Chrome Bookmark Search                                                                                                |
|          `!hfh` | Firefox History Search                                                                                                |
|          `!hfb` | Firefox Bookmark Search                                                                                               |
|          `!hzh` | Zen History Search                                                                                                    |
|          `!hzb` | Zen Bookmark Search                                                                                                   |
|          `!hah` | Arc History Search                                                                                                    |
|          `!hab` | Arc Bookmark Search                                                                                                   |
|          `!hbh` | Brave History Search                                                                                                  |
|          `!hbb` | Brave Bookmark Search                                                                                                 |
|          `!heh` | Edge History Search                                                                                                   |
|          `!heb` | Edge Bookmark Search                                                                                                  |
|                 | **Twitter, Instagram, LinkedIn, Mastodon, and Facebook usernames**                                                    |
|           `!@t` | Link text as Twitter username                                                                                         |
|           `!@i` | Link text as Instagram username                                                                                       |
|           `!@f` | Link text as Facebook username                                                                                        |
|           `!@l` | Link text as LinkedIn username                                                                                        |
|           `!@m` | Link text as Mastodon username                                                                                        |
|                 | **Utilities**                                                                                                         |
|           `!bl` | Shorten link or search result using Bit.ly (requires `bitly_access_token` in [[Configuration]])                       |
|         `!isgd` | Shorten link or search result using is.gd                                                                             |
|         `!tiny` | Shorten link or search resuts using tinyurl                                                                           |
|           `pop` | Use a popup window to run a DuckDuckGo search                                                                         |
|          `popa` | Use a popup window to run an Amazon Search                                                                            |
|          `popg` | Use a popup window to run a Google Search                                                                             |
|          `popw` | Use a popup window to run a Wikipedia Search                                                                          |