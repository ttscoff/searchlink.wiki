The GitHub search plugin has a lot of variations and deserves its own wiki page.

The first type of search is `!ghu`, or GitHub User search. This will search first for a username, then will search GitHub user's real names for a match. So to find me, you could use `!ghu ttscoff` or `!ghu brett terpstra`, either one will return `[ttscoff](https://github.com/ttscoff "ttscoff")`.

The next type of search is `!gh`, which will search GitHub repositories. You can pass a user (optional) and a search term. You can also use `l:LANG`, `u:user`, `in:readme`, `in:readme`, `in:topics`, and `in:name` all of which can be shortened to `i:r`, `i:t`, etc.

- `!gh ttscoff searchlink` => [ttscoff/searchlink](https://github.com/ttscoff/searchlink "ttscoff/searchlink")
- `!gh u:ttscoff slogger` => [Social logging script for Day One](https://github.com/ttscoff/Slogger "Social logging script for Day One")
- `!gh l:ruby i:n searchlink` => [ttscoff/searchlink](https://github.com/ttscoff/searchlink "ttscoff/searchlink")

The last type of search is `!gist`, or `!giste` to create Gist embeds. A search can be for a specific Gist URL, user/ID, just ID, or a general search term. To create a Gist embed from a gist ID, you would just run `!giste dcd4727b98b8c752682a26a538a39773#file-rouge_bunch-rb`.
