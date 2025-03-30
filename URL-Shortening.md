SearchLink can use Bit.ly, TinyURL, or is.gd to shorten links.

To shorten a known url, you can use:

    !bitly https://brettterpstra.com
    # or !tiny https://brettterpstra.com
    # or !isgd https://brettterpstra.com

To shorten the result of another search, append an underscore and `i`, `b`, or `t`. For example, to search Amazon and then shorten the resulting link (after applying any affiliate string), use:

    !a_b OtherWorld M4 SSD

TinyURL and Bit.ly require API keys:

```yaml
# Generate an access token at https://app.bitly.com/settings/api/
bitly_access_token: xxxxxxxxxxxxxxxxxxxxxxx
bitly_domain: bit.ly # optional

# Generate a tinyurl API key at https://tinyurl.ph/developers
# (login required)
tinyurl_access_token: xxxxxxxxxxxxxxxxxxxxx
```

Is.gd has no authentication requirements and can be used without configuration.