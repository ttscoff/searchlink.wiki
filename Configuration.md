Default values can be specified in the file `~/.config/searchlink/config.yaml`. This file is automatically created when you run SearchLink if it doesn't already exist.

If you know your way around Terminal at all it should be easy enough to edit this file. If you're not a command line user, you'll want to do this from Finder:

1. Open the config directory by pressing <kbd>⇧⌘G</kbd> and pasting `~/.config/searchlink/`
3. Locate `config.yaml` in the file listing
4. Right click on `config.yaml` and choose **Open In...**
5. Select TextEdit (or your preferred text editor)

Below is the full set of options, along with comments describing their effect:

```yaml
# set to true to have an HTML comment included detailing any errors
debug: true
# set to true to have an HTML comment included reporting results
report: true

# use Notification Center to display progress
notifications: false

# when running on a file, back up original to *.bak
backup: true

# Time limit for searches. Increase if your searches are regularly
# timing out
timeout: 15

# change this to set a specific country for search (default US)
country_code: US

# set to true to force inline Markdown links
inline: false

# set to true to add markup and title to "bare" urls
complete_bare: false

# set to true to include a random string in reference titles.
# Avoids conflicts if you're only running on part of a document
# or using SearchLink multiple times within a document
prefix_random: true

# set to true to add titles to links based on the page title
# of the search result
include_titles: false

# set to true to attempt to remove SEO elements from page titles,
# such that "Regular expressions for beginners | Brett Terpstra.com"
# becomes "Regular expressions for beginners"
remove_seo: false

# If the link text is left empty, always insert the page title
# E.g. [](!g Search Text)
empty_uses_page_title: true

# confirm existence (200) of generated links. Can be disabled
# per search with `--v`, or enabled with `++v`.
validate_links: true

# Formatting for social links, use %service%, %user%, and %url%
# E.g. "%user% on %service%" => "ttscoff on Twitter"
#      "%service%/%user%" => "Twitter/ttscoff"
#      "%url%" => "twitter.com/ttscoff"
social_template: "%service%/%user%"

# append affiliate link info to iTunes urls, empty quotes for none
# example:
# itunes_affiliate = "&at=10l4tL&ct=searchlink"
itunes_affiliate: "&at=10l4tL&ct=searchlink"

# to create Amazon affiliate links, set amazon_partner to:
# [tag, camp, creative]
# Use the amazon link tool to create any affiliate link and examine
# to find the needed parts. Set to false to return regular amazon links
# example:
#    amazon_partner: ["bretttercom-20","1789","390957"]
amazon_partner: ["brettterpstra-20", "1789", "9325"]

# Confirm all links with a popup dialog and optional preview
# Preview requires that the Preview URL Service be installed
confirm: false

# To create custom abbreviations for DuckDuckGo Site Searches,
# add to (or replace) the hash below.
# "abbreviation" => "site.url",
# This allows you, for example to use [search term](!bt)
# as a shortcut to search brettterpstra.com (using a site-specific
# DuckDuckGo search). Keys in this list can override existing
# search trigger abbreviations.
#
# If a custom search starts with "http" or "/", it becomes
# a simple replacement. Any instance of "$term" is replaced
# with a URL-escaped version of your search terms.
# Use $term1, $term2, etc. to replace in sequence from
# multiple search terms. No instances of "$term" functions
# as a simple shortcut. "$term" followed by a "d" lowercases
# the replacement. Use "$term1d," "$term2d" to downcase
# sequential replacements (affected individually).
# Long flags (e.g. --no-validate_links) can be used after
# any url in the custom searches.
#
# Use $terms to slugify all search terms, turning
# "Markdown Service Tools" into "markdown-service-tools"
custom_site_searches:
  bt: brettterpstra.com
  btt: http://brettterpstra.com/$term1d/$term2d
  bts: /search/$term --no-validate_links
  md: www.macdrifter.com
  tuaw: www.tuaw.com
  ms: macstories.net
  dd: www.leancrew.com
  spark: macsparky.com
  man: http://man.cx/$term
  dev: developer.apple.com
  dl: http://marked2app.com/download/Marked.zip

# Remove or comment (with #) history searches you don't want
# performed by `!h`. You can force-enable them per search, e.g.
# `!hsh` (Safari History only), `!hcb` (Chrome Bookmarks only),
# etc. Multiple types can be strung together: !hshcb (Safari
# History and Chrome bookmarks).
history_types:
- chrome_history
- chrome_bookmarks
- safari_bookmarks
- safari_history
- firefox_bookmarks
- firefox_history
# You can find your api key here: https://pinboard.in/settings/password
pinboard_api_key: ''
# Generate an access token at https://app.bitly.com/settings/api/
bitly_access_token: ''

# GitHub Personal Access Token (optional)
# github_token: xxxxxxxxxxxxxxxxxxxxx

# Custom Google API key to use Google search (free for 100
# queries/day)
# google_api_key: xxxxxxxxxxxxxxxxxxxxx

# Formatting for social links, use %service%, %user%, and
# %url%
# E.g. "%user% on %service%" => "ttscoff on Twitter"
# "%service%/%user%" => "Twitter/ttscoff"
# "%url%" => "twitter.com/ttscoff"
social_template: "@%user% on %service%"

# Generate an access token at https://app.bitly.com/settings/api/
bitly_access_token: a4ad9989236499ce582f4bfcae2543f30855d23a
bitly_domain: bit.ly

# Affiliate string to append to Setapp links (optional)
# setapp_affiliate_string: 'irgwc=1&clickid=Sx90RgTR0xyKU3Ixy3wLtQ%3AeUkCVBpy1p19D2s0&iradid=343321&irpid=228914&sharedid=&mpaid=3'

# Generate a tinyurl API key at https://tinyurl.ph/developers
# (login required)
tinyurl_access_token: xxxxxxxxxxxxxxxxxxxxx

```

See [[Adding Custom Searches]] for info on the `custom_site_searches` key.
