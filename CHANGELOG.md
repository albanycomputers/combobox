# Changelog

## 1.x-1.0.0-beta1 (2026-12-31)

- New: the `combobox` form element, in list and combo styles.
- Typed text is completed to the one entry it can mean (exact, then
  case-insensitive, then unique prefix), in the browser and on the server.
- Ambiguous text is refused with a list of the entries it could mean.
- Keyboard: typing narrows the list; Down / Up, Alt+Down / F4, Escape, Enter
  and Tab as in Windows and Visual FoxPro. WAI-ARIA combobox pattern.
- Looks like a box to type in: a separate arrow button, and a "Type or choose"
  prompt when empty. `#select_on_entry` selects the text when clicked into.
- Drop-down arrow button: opens the whole list on the current entry (mouse),
  not a Tab stop.
- Cascading boxes through `#ajax`: the event defaults to `change`, the box
  stays enabled during the request, and focus returns to a replaced box.
- Combobox example submodule with a demonstration form, including a Year,
  Month, weeks cascade.
