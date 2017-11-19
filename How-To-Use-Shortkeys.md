*While you're here, please [add a review for Shortkeys](https://chrome.google.com/webstore/detail/shortkeys-custom-keyboard/logpjaacgmcbpdkdchjiaagddngobkck/reviews?hl=en-US&gl=US)!*

# Setup instructions

1. Install the [extension from the Webstore](https://chrome.google.com/webstore/detail/shortkeys-custom-keyboard/logpjaacgmcbpdkdchjiaagddngobkck?hl=en-US&gl=US).
2. Visit [the configuration page](chrome://extensions/?options=logpjaacgmcbpdkdchjiaagddngobkck).
3. Add one or more custom shortcuts to that form (see below for more details).
4. Click "Save".
5. Reload any open tabs to test out your new shortcuts.

**Note that shortcuts DO NOT WORK on the new tab page, because Chrome doesn't allow that.

## Supported keyboard shortcuts

Key combos are zero or more modifiers (`ctrl`, `shift`, etc.) plus one regular key (letter keys, number keys, arrow keys, etc), all joined with `+` signs (for keys to be pressed at the same time) or spaces (for keys to be pressed one after another.

Here are a couple examples:

* `t`
* `ctrl+l` (hold ctrl and press l)
* `t g` (press t then g)
* `shift+h`
* `ctrl+shift+⇑+pageup`
* `alt+f7 r` (hold alt and press F7, release, then press r)

The following modifiers are available: `⇑`, `shift`, `option`, `⌥`, `alt`, `ctrl`, `control`, `command`, and `⌘`.

In addition to regular letters, numbers, and punctuation, the following special keys can be used for shortcuts: `backspace`, `tab`, `clear`, `enter`, `return`, `esc`, `escape`, `space`, `up`, `down`, `left`, `right`, `home`, `end`, `pageup`, `pagedown`, `del`, `delete` and `f1` through `f19`.

## Triggering shortcuts while typing in form fields

By default, shortcuts are disabled when you're typing in a form field. This is because if you have a shortcut like `h`, you wouldn't want it to fire whenever you type an `h` in a form field.

However, this is configurable per shortcut. Here are the steps to enable a specific shortcut while you're typing in a form field:

1. Visit [the configuration page](chrome://extensions/?options=logpjaacgmcbpdkdchjiaagddngobkck).
2. Expand the shortcut you want to enable in form fields.
3. Click the "Activation settings" box to expand it.
4. Check "Active while in form fields".
5. Click "Save".

## Enabling or disabling shortcuts on specific websites

By default, shortcuts are enabled on every website. However, it's possible to set specific shortcuts to only be enabled on certain websites (i.e., "whitelisted"), or to be disabled on specific websites (i.e., "blacklisted").

Here's how to do that:

1. Visit [the configuration page](chrome://extensions/?options=logpjaacgmcbpdkdchjiaagddngobkck).
2. Expand the shortcut you want to enable in form fields.
3. Click the "Activation settings" box to expand it.
4. Choose either "All sites except..." or "Only on specific sites"
5. In the text box, type the sites you want to allow or disallow, one per line. Note that wildcards are supported, so you can type things like `*facebook.com*` or `*mail.google.com*`.
6. Click "Save".

# Frequently Asked Quesitons

## None of my shortcuts are working! Why isn't Shortkeys doing anything?

So you added some shortcuts and they aren't working? Here are some things to try:

* Make sure that you aren't testing on a Chrome Webstore page (because Chrome doesn't allow that).
* Reload the tabs you're using to test.
* Ensure that you're testing on actual websites instead of the new tab page (which Chrome doesn't support).
* Completely close and reopen your entire browser.
* If you're a developer, open up the browser console and press your shortcut key combination to see if you see any JS errors.
* Try testing with a very simple shortcut, such as `ctrl+j` to scroll to the bottom of the page.
* If all else fails, [file an issue](https://github.com/mikecrittenden/chrome-shortkeys/issues).

## Do I use Chrome's keyboard shortcuts settings or Shortkeys settings?

Shortkeys offers 2 methods of adding shortcuts:

1. The Shortkeys options popup, which allows more flexibility and options and power but doesn't allow shortcuts to run when the address bar is focused or when you're on the new tab page (due to Chrome's restrictions on extensions)
2. Chrome's built in "Keyboard Shortcuts" popup, which is more limited in functionality (due to Chrome's restrictions on keyboard shortcuts) but will ensure that your shortcuts will always work no matter what is focused

The main benefit of using Chrome's keyboard shortcut settings is that it will work on special pages (such as on the new tab page) and when the address bar is focused, whereas shortcuts entered from the Shortkeys settings don't have access to that.

The main cons are that you're more restricted in which shortcuts you can enter (for example, you HAVE to use either `cmd`/`ctrl` or `alt`), and you can't enable/disable on specific sites or when typing in form fields.

Some types of actions are supported in both Shortkey's custom settings popup AND Chrome's keyboard shortcuts settings. For example, actions that don't require extra fields/information (such as the Javascript action and the Open Bookmark action) and don't need access to the page (such as the zooming actions) can be added in both places.

To try it out, visit chrome://extensions and scroll to the bottom, then click "Keyboard Shortcuts."