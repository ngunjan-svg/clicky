# Clicky for Mac, version 0.1.2

Show me where to click. Clicky is a pixel helper that Claude Code puts on your screen: it rings the button you need, one step at a time. It never clicks for you. It can also check a terms page against a short list before you accept. Made by Super Nupur.

## What you need
- A Mac.
- Claude Code.
- Apple's Command Line Tools (Clicky builds itself from source on first use). If they are missing, run `xcode-select --install` in Terminal yourself.
- Accessibility permission, which you switch on yourself: System Settings > Privacy & Security > Accessibility. Tick `clicky-mac`, or the app that runs Claude Code (Terminal, iTerm or Claude). To find `clicky-mac` with the + button, press Cmd+Shift+. to show the hidden `.clicky` folder in your home folder, then open `bin`. After an update rebuilds Clicky you may need to remove it from that list and add it again.

## Install
In Terminal, run:

```
claude plugin marketplace add ngunjan-svg/clicky
claude plugin install clicky@supernupur
```

Start a new Claude Code session afterwards.

## 1 minute test
1. Download [the sample page](examples/test-terms.html) (or clone this repository) and open it in Safari. It is a made-up page that saves and sends nothing.
2. In Claude Code, type: `Use Clicky to show me the Say hello button on the sample page in Safari.`
3. Clicky rings the button. You click it. Esc closes Clicky.
4. Then try: `Check these terms with Clicky.` You should get a "Read this first" card about training AI on photos. Not legal advice.

If Claude Code asks before running a command or writing a file, read it and decide.

## Privacy
- Pointing reads element names, values and positions in the front window of the one app named, to find the button. No screenshots, no screen recording.
- To choose the right button, Claude lists the controls and labels in the front window, and that list goes into your Claude conversation. It is more than the one button. In apps it can include email senders and subjects, message or file names, account names and anything else shown as a row, button or link. In browsers it includes the window title and the names of links and buttons on the page. Clicky tries to skip the tab bar and bookmarks bar, but that filter is not guaranteed, so tab and bookmark titles can still reach Claude. Close or move private windows first.
- While the pointer or the terms card is on screen, Clicky checks whether the Esc key is down (to close) and whether the left mouse button is down and where (to move to the next step when you click the ringed spot). It does not record keys or clicks.
- After a terms check that finds nothing on the list, Clicky rings the Accept or Agree button. The ring is not advice to accept. You decide and you click.
- The terms check reads the text of that front window and puts it into your Claude conversation, so it is sent to Claude and kept in your Claude Code transcript like anything else in a chat (a long result may be kept there as a file). Text fields and password fields are skipped. Do not run it on a window with private content.
- Clicky itself saves none of that text and sends nothing anywhere. The card file is deleted as soon as it is read.
- What is kept on your Mac, in `~/.clicky` (only your user can open it): the built helper, a copy of its art and an error log. Claude writes short steps files there (they can hold button names and a window title) and is told to delete them when done.

## Limits
- This is an early version. It has been tried on one Mac.
- The terms check compares against a short list that is incomplete, not checked by a lawyer, and goes out of date. "Nothing listed" means "nothing on our list was found", not "safe". It cannot see text that has not loaded, collapsed sections, linked policies or pictures of text. English only. Not legal advice.
- Chrome needs web accessibility switched on (`chrome://accessibility`) before Clicky can see inside pages.
- Some apps do not tell macOS what their buttons are called. Clicky then cannot ring them.
- The ring is placed on the main screen; several screens have not been tested.

## Feedback, problems, help
- [Send feedback](mailto:info@supernupur.com?subject=Clicky%200.1.2%20feedback)
- [Report a problem](mailto:info@supernupur.com?subject=Clicky%200.1.2%20problem)
- [Help](mailto:info@supernupur.com?subject=Clicky%200.1.2%20help)

Or write to info@supernupur.com and say you are on version 0.1.2, your macOS version, and which app you were using. Please do not send passwords or private page text.

## Uninstall
```
claude plugin uninstall clicky@supernupur
claude plugin marketplace remove supernupur
rm -rf ~/.clicky
```
Then remove `clicky-mac` from System Settings > Privacy & Security > Accessibility. If you ticked Terminal, iTerm or Claude only for Clicky, untick it.
