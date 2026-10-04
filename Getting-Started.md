# Getting started

## Install the package

### npm

```sh
npm install chosen-jjj
```

Load jQuery before Chosen, then load the distributed stylesheet and adapter:

```html
<link rel="stylesheet" href="node_modules/chosen-jjj/dist/css/chosen.css">
<script src="jquery.js"></script>
<script src="node_modules/chosen-jjj/dist/js/chosen.jquery.js"></script>
```

The jQuery adapter also works with AMD and CommonJS loaders. AMD registers a
`jquery` dependency; CommonJS exports the installed `$.fn.chosen` function.
For CommonJS, install jQuery alongside Chosen and make a DOM available before
requiring the packages:

```js
const $ = require('jquery');
const chosen = require('chosen-jjj');

$('.chosen-select').chosen();
```

The Prototype adapter remains a browser-global script. See the
[package boundaries](https://github.com/JJJ/chosen/blob/master/docs/package-boundaries.md)
for import paths and integration details.

### Composer

```sh
composer require jjj/chosen
```

### Download

The [latest GitHub release](https://github.com/JJJ/chosen/releases/latest) includes source and compiled archives. Applications normally need one adapter and the compiled CSS from `dist/`.

## Add a select

```html
<label for="project-members">Project members</label>
<select id="project-members" class="chosen-select" multiple
        data-placeholder="Choose project members">
  <option>Ada Lovelace</option>
  <option>Grace Hopper</option>
  <option>Margaret Hamilton</option>
</select>
```

Initialize it after the element and dependencies are available:

```js
$(".chosen-select").chosen();
```

Chosen keeps the original select in the document. Read and submit its value exactly as you would without Chosen.

## Update options dynamically

Change the native select first, then tell Chosen to rebuild:

```js
$("#project-members")
  .append('<option value="new">New teammate</option>')
  .trigger("chosen:updated");
```

## Destroy an instance

```js
$("#project-members").chosen("destroy");
```

## Upgrade from Chosen 3.x to 4.0

Chosen 4.0.0 is available on npm and in the [GitHub release](https://github.com/JJJ/chosen/releases/tag/4.0.0). For most installations, it is a drop-in upgrade: update the package and matching CSS/JavaScript assets, then keep the same `.chosen()` calls. The original select still supplies form values and events.

Review the [4.0 migration guide](https://github.com/JJJ/chosen/blob/4.0.0/docs/migration-4.md) before upgrading if your application styles or inspects generated markup. Search inputs now default to `type="search"` (use `search_input_type: "text"` for the old markup), and generated accessibility attributes and result labels have changed.

## Upgrade from Harvest Chosen

The maintained npm package is named `chosen-jjj`; it does not replace the abandoned `chosen-js` package in place.

1. Replace the package dependency.
2. Replace old asset paths with `chosen-jjj/dist/...` paths.
3. Rebuild application assets.
4. Review the [changelog](https://github.com/JJJ/chosen/blob/master/CHANGELOG.md), especially developer notes for markup changes.
5. Test application CSS that targets Chosen’s generated structure.

The default initialization and underlying select behavior remain compatible. New behaviors are generally opt-in.
