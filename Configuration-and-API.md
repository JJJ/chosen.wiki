# Configuration and API

Pass options when initializing Chosen:

```js
$(".chosen-select").chosen({
  disable_search_threshold: 10,
  no_results_text: "Nothing matched",
  width: "100%"
});
```

![The maintained options and API reference](images/chosen-options-reference.png)

The live [Options and API reference](https://jjj.github.io/chosen/options.html) is the canonical table of defaults. This page groups the most useful settings by task.

## Search

- `disable_search` and `disable_search_threshold`
- `search_contains`, `search_in_values`, and `case_sensitive_search`
- `split_search_terms` and `enable_split_word_search`
- `min_search_length` and `search_delay`
- `group_search` and `max_shown_results`
- Per-option aliases through `data-search-text`

## Selection

- `allow_single_deselect`
- `max_selected_options`
- `max_items_shown`, `more_items_text`, and `show_fewer_items_text`
- `display_selected_options` and `display_disabled_options`
- `backspace_deletes_choices` and `single_backstroke_delete`
- `multiselect_allow_tab_to_select`
- `hide_results_on_select`

## Bulk actions

Bulk actions are opt-in and affect enabled options. Select all applies to the current filtered result set; Deselect all clears enabled selections while preserving disabled selected options.

```js
$(".chosen-select").chosen({
  allow_select_all: true,
  allow_deselect_all: true,
  select_all_text: "Select visible",
  deselect_all_text: "Clear selections"
});
```

With an empty search, Command/Ctrl+A selects all and Command/Ctrl+Shift+A deselects all. With search text present, Command/Ctrl+A retains normal text-selection behavior.

![Select all and Deselect all in a multiple Chosen control](images/chosen-bulk-actions-dark.png)

## Display

- `placeholder_text_single` and `placeholder_text_multiple`
- `no_results_text` and `results_count_text`
- `display_selected_value` and `include_group_label_in_selected`
- `width`, `dropdown_width`, and `rtl`
- `inherit_select_classes` and `inherit_option_classes`

### Summarizing selected choices

For a multiple select with many selected values, `max_items_shown` keeps the
visible chip list short. This only changes the display; every selected option
remains selected in the original `<select>`. The summary button expands the
hidden chips, then offers “Show fewer...” to return to the compact view.
`max_selected_options` serves a different purpose: it limits selection.

```js
$(".chosen-select").chosen({max_items_shown: 2});
```

The default summary reads “Show 2 more...” when two choices are hidden. Use
`more_items_text` and `show_fewer_items_text` to localize or replace the labels.
See the [live options reference](https://jjj.github.io/chosen/options.html) for
the defaults.

![A multiple select showing two choices and a Show 2 more button](images/chosen-summary-selected.png)

## Events from Chosen

Bind application behavior to the source select:

```js
$(".chosen-select").on("chosen:no_results", function (event, details) {
  console.log(details.chosen);
});
```

Available events include `chosen:ready`, `chosen:maxselected`, `chosen:search_updated`, `chosen:showing_dropdown`, `chosen:hiding_dropdown`, `chosen:search`, and `chosen:no_results`.

## Events sent to Chosen

```js
$(".chosen-select").trigger("chosen:updated");
$(".chosen-select").trigger("chosen:open");
$(".chosen-select").trigger("chosen:close");
```

Use `chosen:activate` to focus the control and `chosen:updated` after changing options, attributes, disabled state, readonly state, or labels on the source select.
