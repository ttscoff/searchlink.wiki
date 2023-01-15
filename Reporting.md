When running SearchLink on a full document, you can configure it to provide a report of results at the end of the document in HTML comments (`report: true`). It can be configured to show only errors, only successes, or both.

There's a Service included called "Jump to SearchLink Error" which, when run while a report/error line is selected, will jump the cursor to the location in the document where the error occurred or the change was made.
