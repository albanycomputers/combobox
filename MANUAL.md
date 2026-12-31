# Combobox manual

## Using the element

```php
$form['town'] = array(
  '#type' => 'combobox',
  '#title' => t('Town'),
  '#options' => backdrop_map_assoc(array('Barnsley', 'Doncaster', 'Rotherham')),
  '#combobox_style' => 'combo',
);
```

### Properties

| Property | Default | Meaning |
|---|---|---|
| `#options` | `array()` | Labels keyed by value, as for a select. One level only (no option groups). Labels must be unique. |
| `#combobox_style` | `'list'` | `'list'`: the value must be one of the options. `'combo'`: text matching no option is accepted as a new value. |
| `#default_value` | | `list` style: an option key. `combo` style: the text. |
| `#select_on_entry` | `TRUE` for list, `FALSE` for combo | Whether clicking into the box selects its text, so that typing replaces it (VFP's `SelectOnEntry`). Browsers always select it on Tab. |
| `#placeholder` | "Type or choose", or "Type…" when `#size` is under 15 | Shown in an empty box, to say it can be typed in. Set `''` for none. |
| `#size`, `#maxlength`, `#required`, `#attributes` | | As for a textfield. |

### The value

- **list** style: the matched option's **key**, as a select would give.
- **combo** style: the matched option's **label**, or the text as typed when
  it matches nothing. Use the same strings for keys and labels
  (`backdrop_map_assoc()`), since the value is the text either way. Test for a
  new entry with `!in_array($value, $options)`.
- An empty box gives `''`.

## How typed text is matched

The same rule runs in the browser and on the server (`combobox_match()`):

1. an **exact** match wins;
2. otherwise a **case-insensitive** match, if there is only one;
3. otherwise a **prefix** match, if there is only one.

If two or more options match at the step that decides, the text is
**ambiguous** and the form shows an error listing them ("Roth could mean more
than one entry in Town: Rotherham, Rothwell"). This applies in combo style
too: accepting "Roth" as a new town is exactly what this element exists to
prevent.

In list style, text matching nothing is an error. In combo style it is a new
value.

## Keys

| Key | List closed | List open |
|---|---|---|
| typing | opens the list narrowed to entries starting with the text, first one highlighted | narrows it |
| Down | opens the whole list | moves the highlight down |
| Up | | moves the highlight up |
| Alt+Down, F4 | opens the whole list on the current entry | closes the list |
| Escape | | closes the list, text unchanged |
| Enter | completes the text, then submits the form as usual | takes the highlighted entry (does not submit) |
| Tab | completes the text and moves on | takes the highlighted entry and moves on |

Leaving the box by mouse completes the text the same way. Clicking an entry
takes it.

The **drop-down arrow** at the right-hand end of the box opens the whole
list on the current entry, as a select list does, and closes it again. It is
not a Tab stop and does not take the focus from the box, so a combobox is a
select list and a text box at once.

## Cascading boxes (Year, then Month, then Week)

Use core's `#ajax`, the Backdrop form of VFP's `Requery()` in
`InteractiveChange`: the next box's options are built in the form builder
from the value just chosen, and the AJAX callback returns that box.

```php
$year = isset($form_state['values']['year']) ? $form_state['values']['year'] : '';
$form['year'] = array(
  '#type' => 'combobox',
  '#title' => t('Year'),
  '#options' => backdrop_map_assoc(range(2026, 1952)),
  '#ajax' => array('callback' => 'mymodule_month_ajax', 'wrapper' => 'month-wrapper'),
  // Changing the year must not report errors elsewhere in the form.
  '#limit_validation_errors' => array(array('year')),
);
$form['month_wrapper'] = array('#type' => 'container', '#attributes' => array('id' => 'month-wrapper'));
$form['month_wrapper']['month'] = array(
  '#type' => 'combobox',
  '#title' => t('Month'),
  '#options' => mymodule_months_for($year),
);
```

What the element does for you:

- **The AJAX event defaults to `change`.** Core only defaults it for the
  types it knows, so without this a combobox's `#ajax` would never fire.
  The script announces `change` once per real change: when an entry is
  taken (Enter, Tab, click) or when the box is left with completed text.
  Leaving a box unchanged sends nothing.
- **The box stays enabled during the request** (`'disable' => FALSE`), so
  typing and Tab carry on normally. Override it in `#ajax` if you need to.
- **Focus comes back** to a combobox the AJAX reply replaced while the
  cursor was in it.

What you do yourself: clear the boxes after the one that changed, so a
month from the old year never stays filled in. Before building them:

```php
if ($form_state['triggering_element']['#name'] == 'year') {
  unset($form_state['input']['month']);
}
```

The example module has a working Year, Month, weeks cascade, where the weeks
(at most five) are a plain row of links that filter the page by date.

## Without JavaScript

The box is a text input with a `<datalist>`, so the browser still offers the
entries, and the server applies the matching rule on submit.

## Theming

`theme_combobox()` renders a `span.combobox` holding the input and its
datalist. The script adds `ul.combobox-listbox` with `li[role=option]`
items; the highlighted one has `.is-active`. The arrow is
`button.combobox-toggle`. `css/combobox.css` uses system
colours (`Field`, `Highlight`) so it fits any theme.

## Developer notes

- The process callback moves `#options` to `#combobox_options`, because core
  validates any element with `#options` against the option keys and would
  refuse a new combo entry.
- `Backdrop.combobox.uniqueOption()` in `js/combobox.js` must stay in step
  with `combobox_match()`.

## Planned

- Multi-column lists with column widths and a bound column, VFP style.
- A Field API widget for list, taxonomy and entity reference fields, with
  Add and Edit buttons beside the box. Add creates an entry deliberately,
  which is also how to add one that starts with an existing entry's text.
- A Views exposed-filter option.
