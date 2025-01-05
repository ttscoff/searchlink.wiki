The GitHub search plugin has a lot of variations and deserves its own wiki page.

The first type of search is `!ghu`, or GitHub User search. This will search first for a username, then will search GitHub user's real names for a match. So to find me, you could use `!ghu ttscoff` or `!ghu brett terpstra`, either one will return `[ttscoff](https://github.com/ttscoff "ttscoff")`.

The next type of search is `!gh`, which will search GitHub repositories. You can pass a user (optional) and a search term. You can also use `l:LANG`, `u:user`, `in:readme`, `in:topics`, and `in:name` all of which can be shortened to `i:r`, `i:t`, etc.

- `!gh ttscoff searchlink` => [ttscoff/searchlink](https://github.com/ttscoff/searchlink "ttscoff/searchlink")
- `!gh u:ttscoff slogger` => [Social logging script for Day One](https://github.com/ttscoff/Slogger "Social logging script for Day One")
- `!gh l:ruby i:n searchlink` => [ttscoff/searchlink](https://github.com/ttscoff/searchlink "ttscoff/searchlink")

The last type of search is `!gist`, or `!giste` to create Gist embeds. A search can be for a specific Gist URL, user/ID, just ID, or a general search term. To create a Gist embed from a gist ID, you would just run `!giste dcd4727b98b8c752682a26a538a39773#file-rouge_bunch-rb`.

### Auth Token

If you're using SearchLink as a Service, then a GitHub authorization token is built in which will give you higher query limits. If you're installing from the command line, you'll need your own Auth token. To add one, generate a new token from GitHub, then create a file at `lib/searchlink/tokens.rb` and add this:

```ruby
module Secrets
  GH_AUTH_TOKEN = 'YOUR_AUTH_TOKEN'
end
```

In all cases (Service, Gem, or command line install), if you want to use your own auth token from GitHub (which should have Gist and Repo (read) permissions), you can add a `github_token` line to your config, e.g.:

```yaml
github_token: github_pat_xxxxxxxx
```

If you're submitting a Pull Request, do not commit this file and upload it to GitHub, the secret scanner will catch it and reject your commit. It should be ignored automatically if you don't touch `.gitignore`.
