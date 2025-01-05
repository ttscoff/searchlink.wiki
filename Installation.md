Download the SearchLinkX.X.X.zip file [from the latest
release](https://github.com/ttscoff/searchlink/releases/latest/)
and double click it to extract the `.workflow` files. Place
them in `HOME/Library/Services` (or just double click them
and it will ask if you'd like to install each one). They
should become available immediately.

> You can install via [Homebrew](https://brew.sh) with the
> command `brew tap tombener/tap && brew install --cask searchlink`

In order to avoid editing the Service directly (and having
your configuration overwritten with every update), you can
create a `~/.config/searchlink/config.yaml` file. See
[[Configuration]].

You can assign a keyboard shortcut as well (highly
recommended). See [the
howto](http://brettterpstra.com/howtos/install-an-os-x-system-service/)
for more information.

In order to use the spellchecking feature, you need to have
`aspell` installed. If you have homebrew on your system, you
can just use `brew install aspell`, or go to the [aspell
homepage](http://aspell.net/) to download a package.

<del>You can get more faster and more accurate page titles
if you have
[Gather](https://brettterpstra.com/projects/gather-cli)
installed. Installing via the downloadable PKG installer is
the easiest method.<del>

<ins>Gather support has been temporarily removed due to
causing more errors than it was worth.</ins>

To install a local binary for use from the command line, see
[[Installing as a Gem]].
