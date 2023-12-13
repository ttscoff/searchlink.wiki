To install SearchLink as a gem with a local binary you can use from the command line, clone the repo with `git clone https://github.com/ttscoff/searchlink.git` or [download the source](https://github.com/ttscoff/searchlink) and unzip it into a new folder.

To enable GitHub features (which is optional and leaving it out will only affect minor functionality), including checking for updates, you'll want to add your own GitHub token to the source. Create a new token by going to your GitHub user profile->Settings->Developer Settings, choosing Personal Access Tokens, and adding a Fine-grained token. Name it SearchLink and give it access to Public Repositories. Then copy the token and create a new file at `lib/tokens.rb` and add this to the file, pasting your new token into the single quotes:

```ruby
module Secrets
  GH_AUTH_TOKEN = 'github_pat_xxxxxxxx'
end
```

When that file is in place (if you choose to use it), you can run `rake clobber package` to generate a new gemfile in `/pkg/searchlink-x.x.x.gem`, where x.x.x is the current version number. Then run `gem install pkg/searchlink-x.x.x.gem` to install it. Once this is run, you should have a binary called `searchlink` available at the command line. If you're using `asdf`, you may need to run `asdf reshim` to make the binary available.

### Using the binary

The `searchlink` binary can take piped input, or run on files provided as arguments. To run with piped input:

```console
echo '!brettterpstra.com project searchlink' | searchlink`
```

You can run it on the current contents of the clipboard on macOS using `pbpaste`:

```console
pbpaste | searchlink
```

To run it on an entire file, just use `searchlink FILENAME.md`. Multiple filenames can be provided, and by default the results will overwrite the file. To output the results to STDOUT instead of overwriting the file, use `searchlink --stdout FILENAME.md`.

### Aliasing searchlink

You may want to create a shortcut that makes it easier to get a bare link out of the binary without echo statements or piping. I'd recommend one called `sl` that took the arguments and turned them into:

```bash
echo "$@!!" | searchlink
```

That will pass all arguments and add `!!` at the end, which causes SearchLink to output just a bare URL without any additional markup. Then (on Mac) you can copy the result to the clipboard with `sl '!g my search' | pbcopy`.
