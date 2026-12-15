# MacTweaks 0.4.2

Middle-click paste is more reliable:

- Selections in Slack, Claude, browsers and other Chromium/Electron apps are remembered in full. Before,
  a single stray character was sometimes remembered instead.
- Dragging a window by its title bar, resizing it or dragging a scroll bar no longer replaces the
  remembered text.
- Option and Command drag selections are remembered too.
- A middle click on a field in a window behind others pastes into that field, never into the app that
  was in front. The paste stops if you click elsewhere or move the pointer away meanwhile.
- Your clipboard is never touched while it holds a password from a password manager, and it stays on
  this Mac during a paste.
- New "Don't remember selections from" list in Settings › Mouse & Trackpad, with password managers
  listed by default. The remembered text is also forgotten when the screen locks or the Mac sleeps.
- Terminal is added to "Don't paste in", since it pastes on middle click itself.

Every module's settings page now warns when Accessibility access is missing, with a button that opens
System Settings.
