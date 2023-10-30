You can highlight any text and run SearchLink. By default, it will run a DuckDuckGo search and replace the text with a Markdown link to the first result. If you end the selected text with "!!", it will only output the url. This form is good for quick searches from LaunchBar or Alfred. If you end the search with a "^" --- which can be before or after a "!!" --- it will copy the result to the clipboard and not print anything out.

To search DuckDuckGo for a link to [MailMate](http://freron.com/) and copy it to your clipboard, you just use:

    mailmate app !!^

You can also run a basic search with one of the `!args` listed below. Start the selection or input with `!arg` (where "arg" is the search abbreviation) and all of the text after it in the selection becomes the search terms for that type.

To run a "software" search for MailMate and output only a link:

    !s mailmate!!

Running just `!s mailmate` will replace the selection with a full Markdown link.

These searches are designed for quick, on-the-fly searching.

You can also create a reference-format Markdown link by placing a colon (":") at the end of the query. That lets you write a query on a line by itself and turn it into a link you can use later while writing.

![Reference format](https://brettterpstra.com/uploads/2014/04/searchlink_referencelink.gif)

In single line searches, text in parenthesis or double quotes will be used as the link title (parenthesis removed during the search).

For different types of search matching, see [[Search String Syntax]].
