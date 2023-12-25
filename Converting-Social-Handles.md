As a shortcut to creating links to social media services, you can turn a username into a full link in a single line search. Start the username with a letter indicating the service, followed by an `@`, and the rest will be figured out. If there's no preceding letter, the conversion defaults to Twitter or Mastodon, depending on whether the handle has an @ in the middle or not.

    @ttscoff => [twitter.com/ttscoff](https://twitter.com/ttscoff)
    @ttscoff@nojack.easydns.ca => [Mastodon/ttscoff@nojack.easydns.ca](https://nojack.easydns.ca/@ttscoff)
    i@ttscoff => [instagram.com/ttscoff](https://www.instagram.com/ttscoff/)
    f@ttscoff => [facebook.com/ttscoff](https://www.facebook.com/ttscoff)
    l@BrettTerpstra => [linkedin.com/in/BrettTerpstra](https://www.linkedin.com/in/BrettTerpstra/)

You can format the way the text of the link appears using the `social_template` setting in `~/.config/searchlink/config.yaml`. This is a template string using the placeholders `%user%`, `%url%`, and `%service%`.

    # Formatting for social links, use %service%, %user%, and %url%
    # E.g. "%user% on %service%" => "ttscoff on Twitter"
    #      "%service%/%user%" => "Twitter/ttscoff"
    #      "%url%" => "twitter.com/ttscoff"
    social_template: "%service%/%user%"

These conversions can be used in the advanced search format with `[handle](!@t)`. This works with `!@t`, `!@m`, `!@i`, and `!@l`.
