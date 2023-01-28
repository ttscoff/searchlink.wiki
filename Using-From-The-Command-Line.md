SearchLink is designed to run as a macOS System Service (Quick Action), but can function from the command line as well. You have two options for running it locally. First, check out the source code [from the repo](https://github.com/ttscoff/searchlink "ttscoff/searchlink"). From within that source code directory, you can run `bundle install`, and then be able to execute SearchLink with `bundle exec bin/searchlink`. But that won't be of much use from elsewhere on your system. Here are the two options:

1. Running the "compile.rb" script in the root folder will generate a `searchlink.rb` script that is fully self contained. You could make that executable and link it to `/usr/local/bin` or `/opt/homebrew/bin` and be able to access it anywhere.
2. SearchLink can be installed as a gem. It's not available on any gem server, but if you run `rake package` and then `gem install pkg/searchlink-X.X.X.gem`, you'll get a `searchlink` executable in your path.

The SearchLink executable takes its input on STDIN, meaning you have to pipe text to it. For example, `echo '[%](!gh ttscoff searchlink) | searchlink`. Results are returned to STDOUT, so you can pipe them or redirect them as desired. This is the way the Service functions as well, it just adds the capability to pick up and replace selected text in macOS text fields.

If you want to pass entire files to it, do so as arguments, e.g. `searchlink FILE.md`. Depending on your settings, a `.bak` file will be created and the contents of the original file will be replaced.

While you can add plugins to the source code, add them to the `searchlink.rb` requires, and compile them into the executable installed with either method, SearchLink automatically checks `~/.local/searchlink/plugins` for custom plugins and that makes maintaining them easier. If you do have a great plugin you'd like to share, please make a pull request to the main repo!
