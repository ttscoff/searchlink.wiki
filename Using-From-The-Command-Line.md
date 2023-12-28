SearchLink is designed to run as a macOS System Service (Quick Action), but can function from the command line as well. You have two options for running it locally. First, check out the source code [from the repo](https://github.com/ttscoff/searchlink "ttscoff/searchlink"). From within that source code directory, you can run `bundle install`, and then be able to execute SearchLink with `bundle exec bin/searchlink`. But that won't be of much use from elsewhere on your system. Here are the two options:

1. Running the `compile.rb` script in the root folder will generate a `searchlink.rb` script that is fully self contained. You could make that executable and link it to `/usr/local/bin` or `/opt/homebrew/bin` and be able to access it anywhere.
2. SearchLink can be installed as a gem. See [Installing as a gem](#installing-as-a-gem) below.

### Enabling GitHub features

To enable GitHub features (which is optional and leaving it out will only affect minor functionality), including checking for updates, you'll want to add your own GitHub token to the source before using either installation method. Create a new token by going to your GitHub user profile->Settings->Developer Settings, choosing Personal Access Tokens, and adding a Fine-grained token. Name it SearchLink and give it access to Public Repositories. Then copy the token and create a new file at `lib/tokens.rb` and add this to the file, pasting your new token into the single quotes:

```ruby
module Secrets
  GH_AUTH_TOKEN = 'github_pat_xxxxxxxx'
end
```


### Using the binary

The `searchlink` binary can take piped input, or run on files provided as arguments. To run with piped input:

```console
echo '!brettterpstra.com project searchlink' | searchlink
```

Results are returned to STDOUT, so you can pipe them or redirect them as desired.

You can run it on the current contents of the clipboard on macOS using `pbpaste`:

```console
pbpaste | searchlink
```

To run it on an entire file, just use `searchlink FILENAME.md`. Multiple filenames can be provided, and by default the results will overwrite the file (a .bak file will be created). To output the results to STDOUT instead of overwriting the file, use `searchlink --stdout FILENAME.md`.

### Aliasing searchlink

You may want to create a shortcut that makes it easier to get a bare link out of the binary without echo statements or piping. I'd recommend one called `sl` that took the arguments and turned them into:

```bash
echo "$@!!" | searchlink
```

That will pass all arguments and add `!!` at the end, which causes SearchLink to output just a bare URL without any additional markup. Then (on Mac) you can copy the result to the clipboard with `sl '!g my search' | pbcopy`.


### Adding plugins

While you can add plugins to the source code, add them to the `searchlink.rb` requires. If you add a line that says `#import` before the require statement, the contents of the file will be included when `compile.rb` is run. SearchLink automatically checks `~/.config/searchlink/plugins` for custom plugins and that makes maintaining them easier. If you do have a great plugin you'd like to share, please make a pull request to the main repo!

### Installing as a gem

#### Using Rubygems

To install via RubyGems, just run:

    gem install searchlink

If you run into errors, try running:

    gem install --user-install searchlink

And if all else fails, you may have luck using `sudo`:

    sudo gem install searchlink

Update to the latest version by re-running the above command.

You can also install using brew-gem with `brew gem install searchlink`.

#### Manual gem installation

To install SearchLink as a gem with a local binary you can use from the command line, clone the repo with `git clone https://github.com/ttscoff/searchlink.git` or [download the source](https://github.com/ttscoff/searchlink) and unzip it into a new folder.

Run `bundle install`. If that's successful, you can run `rake package` to generate a new gemfile in `/pkg/searchlink-x.x.x.gem`, where x.x.x is the current version number. Then run `gem install pkg/searchlink-x.x.x.gem` to install it. Once this is run, you should have a binary called `searchlink` available at the command line. If you're using `asdf`, you may need to run `asdf reshim` to make the binary available.

```bash
$ bundle install
$ rake clobber package
$ gem install pkg/searchlink-x.x.x.gem
```

Update at to the latest version by doing a `git pull` (or manually updating the contents) and running `rake clobber package`, then using `gem install pkg/searchlink-x.x.x.gem` again.
