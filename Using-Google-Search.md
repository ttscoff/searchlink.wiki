By default SearchLink will use DuckDuckGo search, which generally yeilds correct results. However, Google can be a little more accurate, but requires that you add an API key to the configuration.

To get an API key:

Log into your Google account and visit [this page](https://developers.google.com/custom-search/v1/introduction).

Click on "Get a Key".

![](images/1-get_a_key.png)

Create a new project.

![](images/2-create_a_project.png)

Name the project "SearchLink".

![](images/3-name_the_project.png)

Click on Show Key.

![](images/4-show_key.png)

Copy the key.

![](images/5-copy_key.png)

In `~/.config/searchlink/config.yaml`, add or edit the key `google_api_key` with your new key.

```yaml
google_api_key: xxxxxxxxxxxxxxxxxxxxxxxxxx
```

Now using `!gg` will use Google directly, and most search functions will default to using Google instead of DuckDuckGo.
