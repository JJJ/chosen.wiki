# Styling and themes

Chosen ships usable default styles without imposing an application theme. Load application overrides after `chosen.css`.

The example pages support the operating-system color scheme and include a Light mode / Dark mode switch for testing.

| Light | Dark |
| --- | --- |
| ![Chosen example page in light mode](images/chosen-theme-light.png) | ![Chosen example page in dark mode](images/chosen-theme-dark.png) |

## Useful selectors

| Part | Selector |
| --- | --- |
| Generated wrapper | `.chosen-container` |
| Closed single control | `.chosen-single` |
| Multiple selection area | `.chosen-choices` |
| Dropdown | `.chosen-drop` |
| Search field | `.chosen-search input` |
| Results list | `.chosen-results` |
| Active result | `.active-result` |
| Highlighted result | `.highlighted` |
| Selected result | `.result-selected` |
| Selected multiple choice | `.search-choice` |
| Disabled instance | `.chosen-disabled` |

## Scope styles to one control

A select with `id="project-members"` receives a generated container with `id="project_members_chosen"`. Punctuation is changed to underscores before the `_chosen` suffix is added.

```css
#project_members_chosen .chosen-single {
  min-height: 36px;
}
```

You can also set `inherit_select_classes: true` and scope styles through an application class copied from the native select.

## Search highlighting

Matched text uses an `<em>` element inside each result. Change its appearance without changing search behavior:

```css
.chosen-container .chosen-results li em {
  font-style: normal;
  font-weight: 700;
  text-decoration: none;
}
```

The SCSS source exposes variables for highlight font style, weight, and decoration.

## Dark mode

For application themes, override the control, dropdown, inputs, results, choices, and state colors together. Do not change only the page background; Chosen’s dropdown and search input have their own backgrounds and borders.

Use the maintained demo’s dark rules in [`docs/docsupport/style.css`](https://github.com/JJJ/chosen/blob/master/docs/docsupport/style.css) as a complete example.

## Layout problems

If the source select is hidden when Chosen initializes, pass an explicit `width`. Use `dropdown_width` when the result menu should be wider than the closed control.

A dropdown is still an element inside its containing block. An ancestor with `overflow: hidden` can clip it; remove that clipping rule, move the control, or provide application-specific overlay behavior.
