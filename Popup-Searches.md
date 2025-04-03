Popup Searches allow you to open a small browser with search results, either to confirm a search result before shortening, or to actually run a DuckDuckGo or Google search.

The Preview URL Service must be installed for Popup Searches to work. The file `Preview URL.workflow` is included in the distribution download. Just double click it to install.

The available searches are:

| Keyword | Search |
| :----: | :---- |
| !pop | Popup DuckDuckgo search |
| !popg | Popup Google search |
| !popa | Popup Amazon search |
| !popw | Popup Wikipedia search |

Whatever URL the browser is pointing to when you hit "OK" will be inserted.

![Popup Searches](https://cdn3.brettterpstra.com/uploads/2025/04/popup-search.webm)

By adding `++c` to the end of a search, you'll get a confirmation dialog. That dialog will have a "Preview" button that will open the popup search. Navigating within that window is possible, and if you hit "OK" on a different page than the original search result, that final URL will be inserted.