SearchLink is published as a Ruby gem. Installing it gives you a `searchlink` command you can use from the terminal, in scripts, or from a launcher.

### Install

SearchLink requires Ruby 2.6 or newer.

```
gem install searchlink
```

If that fails on permissions, install it for your user account:

```
gem install --user-install searchlink
```

Run the same command again to update. You can also install it with [brew-gem](https://github.com/sportngin/brew-gem):

```
brew gem install searchlink
```

If you use asdf, run `asdf reshim` after installing so the `searchlink` binary is on your `PATH`.

### Basic usage

Pipe a search to `searchlink`. The result is printed to standard output.

```console
echo '!g searchlink markdown' | searchlink
```

On macOS, run it on whatever is on the clipboard:

```console
pbpaste | searchlink
```

Pass one or more text files to process them in place. A `.bak` copy is written first.

```console
searchlink notes.md
```

Print the result instead of overwriting the file with `--stdout`. Skip the backup with `--no-backup`.

```console
searchlink --stdout notes.md
```

End a query with `!!` to get only the URL, with no Markdown around it:

```console
echo '!g searcn term!!' | searchlink
```

`searchlink --help` lists the available searches. `searchlink --version` prints the installed version.

Search strings work the same way they do in the Service. See [[Basic Search Format]], [[Available Searches]], and [[Using from the Command Line]].
