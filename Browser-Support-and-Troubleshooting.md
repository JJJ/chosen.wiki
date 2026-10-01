# Browser support and troubleshooting

Chosen’s original compatibility target includes Chrome, Firefox, Safari, and Internet Explorer 9. The maintained automated browser suite currently runs in Chrome with jQuery 4.0, 3.5, 1.12, and 1.7, plus Prototype 1.7. Mobile WebKit scenarios have separate coverage.
The jQuery adapter focuses its native search input directly after selection, so
it does not require jQuery's deprecated `.focus()` event shorthand.

This describes test coverage, not a promise that every historical browser receives equal maintenance.

## Check support before initialization

```js
if ($.fn.chosen.browser_is_supported()) {
  $(".chosen-select").chosen();
}
```

## Chosen does not reflect new options

Modify the existing native select and trigger `chosen:updated`:

```js
$("#country").append('<option value="new">New option</option>');
$("#country").trigger("chosen:updated");
```

If application code replaces the entire `<select>` node, initialize Chosen on the new node.

## Width is zero or incorrect

A hidden select cannot be measured reliably unless it has an explicit CSS
width. Chosen uses that width when available. Otherwise, initialize after the
select becomes measurable or pass a width:

```js
$(".chosen-select").chosen({ width: "100%" });
```

If options are added after Chosen initializes and the control keeps its old
width, initialize with `recalculate_width_on_update: true`, then trigger
`chosen:updated`. An explicit `width` continues to take precedence.

## Dropdown is clipped

Check ancestors for `overflow: hidden`, `overflow: auto`, transforms, stacking contexts, and modal-specific layout rules. `z-index` cannot escape ancestor clipping.

Chosen supports opening upward when there is not enough viewport room, but it does not move its dropdown to the document body.

## Mobile behavior

The maintained fork initializes on mobile browsers. By default, its single and multiple pickers use an anchored dropdown, which can open upward near the bottom of the viewport. Set `mobile_fullscreen: true` to use the visible viewport on touch screens up to 600px wide. The opt-in view follows viewport changes as the keyboard opens, lets results scroll, and adds a Close button. React uses `mobileFullscreen`. The Prototype and jQuery adapters have phone-sized WebKit tests for tapping a single select, searching, and selecting an option; the Prototype tap behavior was corrected in [PR #183](https://github.com/JJJ/chosen/pull/183).

![Prototype single select open in a phone-sized WebKit viewport](images/chosen-phone-single.png)

![Opt-in full-screen project picker in a phone-sized WebKit viewport](images/chosen-mobile-fullscreen.png)

Chosen keeps search input text at least 16px on touch devices to avoid iPhone Safari's automatic focus zoom. The rest of the control keeps its configured font size, and users can still zoom the page normally. The screenshot uses the touch sizing from PR #184.

This screenshot comes from a desktop WebKit phone-size test, which does not show the iOS on-screen keyboard. The 16px search input was also tested on a physical iPhone in Safari and stopped the focus zoom observed before the change.
The full-screen screenshot also comes from emulated phone-sized WebKit and does not show the physical on-screen keyboard.

When reporting a mobile bug, include:

- Chosen version and adapter
- jQuery or Prototype version
- Device and OS version
- Browser and version
- A reduced page or repository
- Exact tap, focus, keyboard, and scrolling steps

## Native required-field messages

Keep `required` on the native `<select>` so browser constraint validation remains authoritative. When `reportValidity()` reports an invalid value, Chosen temporarily aligns the native select with its visible control. It restores the select's original inline styles after a valid choice, form reset, or teardown. This applies to jQuery, Prototype, Vanilla, and React.

Use the [Validation Styling demo](https://jjj.github.io/chosen/#validation-styling) to try the Check validity buttons. The screenshot shows Chrome's native required-field message beside the single-select control; popup wording and appearance vary by browser.

![Chrome required-field message beside the Chosen control](images/chosen-validation-tooltip.png)

## Content Security Policy

Chosen can initialize under `script-src 'self'` and `style-src 'self'` without
`unsafe-inline`. Load Chosen's stylesheet, library script, and your own
initialization script from allowed external URLs. If the browser reports a
blocked **inline script**, that application script did not run; move it to an
allowed external file or give it a nonce or hash permitted by your policy.

Harvest [#3146](https://github.com/harvesthq/chosen/issues/3146) also exposed
one Chosen-generated inline width attribute on the classic multiple-select
search input. The fork removed it because `chosen.css` already supplies the
initial width. Runtime property updates still size controls. Strict-policy
browser checks cover jQuery, Prototype, Vanilla, and React in Chromium and
WebKit. See the [CSP integration guide](https://github.com/JJJ/chosen/blob/master/docs/csp.md)
for a policy and initialization example.

## Replacement characters in option text

Chosen displays the browser's decoded native `<option>` text. Cyrillic options
such as “Привет” and “Київ” rendered and searched correctly in jQuery and
Prototype under Chromium and WebKit with a UTF-8 page. If the control shows
`�` characters, inspect the original select's option text before Chosen
initializes and check the page or server response encoding. Chosen cannot
reconstruct letters after the browser has replaced invalid source bytes.

## A shortcut character appears in search

If a keyboard handler in another editable element triggers `chosen:open`,
Chosen focuses its search input. The browser may then insert the same keypress
character there. This reproduces with `@` from a contenteditable element in
Chromium and WebKit. Call `event.preventDefault()` for the application shortcut
before triggering `chosen:open` so the character is not inserted.

## Options do not refresh after an AJAX response

Update the original select's `<option>` elements and selected value, then
trigger `chosen:updated` on that same select. Use
`$(select).trigger('chosen:updated')` with jQuery or
`select.fire('chosen:updated')` with Prototype. If the response replaces the
select node, destroy Chosen on the old select first, then initialize Chosen on
the new node. The old generated control sits beside the select and remains
otherwise. Two successive native option
replacements and updates worked in both editions under Chromium and WebKit.

## Search or focus changed after a library upgrade

Reproduce with the same markup against the [current demo](https://jjj.github.io/chosen/). Check for application handlers that move focus during Chosen’s `change` event, stale copied markup, and CSS targeting old generated structure.

## Report a bug

[Open an issue](https://github.com/JJJ/chosen/issues/new) with a reduced reproduction. Screenshots help with layout problems; a short recording helps with focus, touch, or scrolling behavior.
