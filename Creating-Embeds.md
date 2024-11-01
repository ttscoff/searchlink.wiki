You can create various iframe-style embeds for YouTube, Apple Music, and Twitter.

Use `!amalbe` (embed album) or `!imsonge` (embed song) to create an Apple Music embed:

	!amsonge K.flay The Muck =>

	<iframe src="https://embed.music.apple.com/us/album/1604651969?i=1604652190&app=music&at=10l4tL&ct=searchlink" allow="autoplay *; encrypted-media *;" frameborder="0" height="150" style="width:100%;max-width:660px;overflow:hidden;background:transparent;" sandbox="allow-forms allow-popups allow-same-origin allow-scripts allow-top-navigation-by-user-activation"></iframe>

Use `!yte` to create a YouTube embed for a YouTube search result:

	!yte Car thieves vs the final glitter bomb =>

	<iframe width="560" height="315" src="https://www.youtube.com/embed/iWeu2dxHRDg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Use `!te` to create an embedded Tweet from a Tweet URL

	!te https://twitter.com/brianmueller333/status/1613951779707699200?s=61&t=X8acmdxPWJCq88l1j4Z6eg =>

	<blockquote class="twitter-tweet"><p lang="en" dir="ltr">How do people use the stock Twitter app?</p>&mdash; Brian Mueller (@BrianMueller333) <a href="https://twitter.com/BrianMueller333/status/1613951779707699200?ref_src=twsrc%5Etfw">January 13, 2023</a></blockquote>
	<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

See [[Plugins]] for info on how to create your own embed plugins.
