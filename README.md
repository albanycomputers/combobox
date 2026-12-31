# Combobox

A keyboard-first combo box form element for Backdrop CMS, in the manner of a
Visual FoxPro or Windows combo box.

What you type is completed to the one entry it can mean. Type `Hel` where the
list holds *Hello* and *Goodbye*, press Enter, and the value is *Hello*, never
a new entry called "Hel". A browser's own `<input list>` and most
autocomplete widgets store whatever was typed, which is how a list ends up
holding both "UK" and "United Kingdom".

The same rule runs on the server, so the element behaves correctly with
JavaScript turned off.

## Features

- Two styles: **list** (the value must be one of the entries) and **combo**
  (an entry not in the list is accepted as new).
- A drop-down arrow opens the whole list, as a select list does; or type.
- Typing narrows the list and highlights the first match.
- Down / Up move the highlight; Alt+Down or F4 opens and closes the list;
  Escape closes it; Enter or Tab takes the highlighted entry.
- Text that could mean more than one entry is refused with a clear message,
  rather than guessed at or added.
- Accessible: follows the WAI-ARIA combobox pattern, and works in high-contrast
  modes.
- No third-party library.

## Requirements

None beyond Backdrop CMS core.

## Installation

- Install this module using the official Backdrop CMS instructions at
  https://docs.backdropcms.org/documentation/extend-with-modules.
- Developers use the `combobox` element in their forms; see MANUAL.md.
- To try it, also enable **Combobox example** and visit
  Configuration > Development > Combobox example.

## Documentation

Additional documentation is located in the Wiki:
https://github.com/backdrop-contrib/combobox/wiki/Documentation

## Issues

Bugs and feature requests should be reported in the Issue Queue:
https://github.com/backdrop-contrib/combobox/issues

## Security

Reviewed on 31 December 2026 for the kinds of vulnerability reported in the
Drupal security advisories of 7 October to 21 December 2026. Those advisories
were for Drupal and do not apply to Backdrop directly; this module was checked
for the same classes of mistake.

Please report security issues privately to security@backdropcms.org, not in the
issue queue.

## Current Maintainers

- Steve Moorhouse (albanycomputers) (https://github.com/albanycomputers)

## Credits

- Written for Backdrop CMS by Steve Moorhouse, Albany Computer Services.

## Notes About Use of AI

This module was developed with significant help from AI tools, which were used to write code, plan features and test. The maintainer directs the work, and reviews the code before a full release. Alpha and beta versions are for testing, and may not have been fully reviewed yet.

Please look over the code and tell us about anything odd, or anywhere it doesn't follow Backdrop best practice. Issues and pull requests are welcome.

## License

This project is GPL v2 software. See the LICENSE.txt file in this directory
for complete text.
