*While you're here, please [add a review for Shortkeys](https://chrome.google.com/webstore/detail/shortkeys-custom-keyboard/logpjaacgmcbpdkdchjiaagddngobkck/reviews?hl=en-US&gl=US)!*

### None of my shortcuts are working! Why isn't Shortkeys doing anything?

So you added some shortcuts and they aren't working? Here are some things to try:

* Make sure that you aren't testing on a Chrome Webstore page (because Chrome doesn't allow that).
* Reload the tabs you're using to test.
* Ensure that you're testing on actual websites instead of the new tab page (which Chrome doesn't support).
* Completely close and reopen your entire browser.
* If you're a developer, open up the browser console and press your shortcut key combination to see if you see any JS errors.
* Try testing with a very simple shortcut, such as `ctrl+j` to scroll to the bottom of the page.
* If all else fails, [file an issue](https://github.com/mikecrittenden/chrome-shortkeys/issues).

### Do I use Chrome's "Keyboard Shortcuts" settings or the Shortkeys options page?

Shortkeys offers 2 methods of adding shortcuts:

1. The **Shortkeys options popup**, which allows more flexibility and options and power but doesn't allow shortcuts to run when the address bar is focused or when you're on the new tab page (due to Chrome's restrictions on extensions)
2. Chrome's **built in "Keyboard Shortcuts" popup**, which is more limited in functionality (due to Chrome's restrictions on keyboard shortcuts) but will ensure that your shortcuts will always work no matter what is focused

The main benefit of using Chrome's keyboard shortcut settings is that it will work on special pages (such as on the new tab page) and when the address bar is focused, whereas shortcuts entered from the Shortkeys settings don't have access to that.

The main cons are that you're more restricted in which shortcuts you can enter (for example, you HAVE to use either `cmd`/`ctrl` or `alt`), and you can't enable/disable on specific sites or when typing in form fields.

Some types of actions are supported in both Shortkey's custom settings popup AND Chrome's keyboard shortcuts settings. For example, actions that don't require extra fields/information (such as the Javascript action and the Open Bookmark action) and don't need access to the page (such as the zooming actions) can be added in both places.

To try it out, visit chrome://extensions and scroll to the bottom, then click "Keyboard Shortcuts."