GMEdit supports snippets in standard Ace format.

You can access snippet definitions for different editing modes via a dropdown in Preferences.

See [Ace repository](https://github.com/ajaxorg/ace/tree/master/lib/ace/snippets) for examples of snippets for existing languages (`.snippets` files) or [this doc](https://cloud9-sdk.readme.io/docs/snippets) for a general explanation of syntax.

For example, you could add a for-loop snippet by adding
```
snippet for
	for (${1:i} = ${2:0}; ${3:$1 < 10}; $1${4:++}) {
		${5:/* code */}
	}

```
to snippet definitions. Then you can find your snippet in auto-completion menu, press Tab/Enter to insert it, and use Tab/Shift+Tab to navigate between it's items as you fill them out.

**NB!** Ace snippet syntax is sensitive to indentation - any snippet should be followed by one or more lines with no indentation, and you should use consistent tab-based indentation (no zero-indent gaps) in the snippets themselves. Enable "Show invisibles" in Ace settings if you are unsure of what you are inserting.