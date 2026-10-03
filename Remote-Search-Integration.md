# Remote search integration

Chosen keeps the native `<select>` as the source of form values. For a large collection, search on your server and add only a bounded page of matches to the select. The opt-in `chosen-jjj/remote` helper keeps selected `<option>` elements when replacing results, even if the latest page does not contain them.

![A bounded project search with a selected option and two remote matches](images/chosen-remote-search.png)

Try the working examples in the [jQuery](https://jjj.github.io/chosen/#remote-source-integration), [Prototype](https://jjj.github.io/chosen/index.proto.html#remote-source-integration), [Vanilla](https://jjj.github.io/chosen/native.html#remote-source-integration), and [React](https://jjj.github.io/chosen/react.html#remote-source-integration) demos. They simulate an asynchronous provider, retain selected native values, and ignore stale responses.

## Server response

Return a small page of records with stable, unique string values and labels:

```json
[{"value":"beacon","label":"Beacon"},{"value":"ember","label":"Ember"}]
```

Search and cap results on the server. The demos show up to six records, wait for two search characters, and use a 150 ms search delay. Do not load the entire collection into the browser.

## Connect an application

Import `connectRemoteSelect` from `chosen-jjj/remote`, or load the browser build at `docs/chosen.remote.js` to use `ChosenRemote.connectRemoteSelect`. Initialize Chosen first. The loader receives `(query, { signal, limit })` and returns an array or Promise of `{ value, label }` records. The helper defaults to a two-character minimum and a 50-record page, aborts or ignores stale responses, removes duplicate values, and inserts labels as text. Search and cap on the server as well.

```js
import { connectRemoteSelect } from 'chosen-jjj/remote';

const select = document.querySelector('#projects');
const field = $(select).chosen({
  search_matcher: () => true,
  min_search_length: 2,
  search_delay: 150
});

const remote = connectRemoteSelect(select, {
  async load(query, { signal, limit }) {
    const url = `/api/projects?q=${encodeURIComponent(query)}&limit=${limit}`;
    const response = await fetch(url, { signal });
    if (!response.ok) throw new Error('Project search failed');
    return response.json();
  },
  subscribe(search) {
    const handler = (event, data) => search(data.search_term);
    field.on('chosen:search_updated', handler);
    return () => field.off('chosen:search_updated', handler);
  },
  update() { field.trigger('chosen:updated'); }
});

// On teardown:
remote.dispose();
field.chosen('destroy');
```

The [complete guide](https://github.com/JJJ/chosen/blob/master/docs/remote-search.md) includes a status callback, all four edition examples, and the React `useRemoteOptions` hook. The demos use a simulated provider in [`remote-demo.js`](https://github.com/JJJ/chosen/blob/master/docs/docsupport/remote-demo.js); replace it with your endpoint.

For a remote React **single** select, pass `disableSearchThreshold={-1}` to
`Chosen`. This keeps its search editable before the first result and after an
empty response. Pass initially selected records to `useRemoteOptions`; the
[proposed follow-up in PR #218](https://github.com/JJJ/chosen/pull/218) retains
their attributes while accepting newer labels from remote pages and restores
the controller correctly under React Strict Mode.

| Edition | Search notification | Refresh results |
| --- | --- | --- |
| jQuery | `chosen:search_updated`, `data.search_term` | `$(select).trigger('chosen:updated')` |
| Prototype | `chosen:search_updated`, `event.memo.search_term` | `select.fire('chosen:updated')` |
| Vanilla | `chosen:search_updated`, `event.detail.search_term` | `chosen.update()` |
| React | `onSearchUpdated(query)` | Pass `useRemoteOptions().options` to the component and keep its `value` prop controlled |

This helper keeps only selected options and a bounded result page in the browser. It does not virtualize an already populated select or add automatic infinite scrolling. Free-text creation remains a separate opt-in feature. The initial recipe landed in [PR #209](https://github.com/JJJ/chosen/pull/209), and the package API in [PR #216](https://github.com/JJJ/chosen/pull/216), following [Harvest #79](https://github.com/harvesthq/chosen/issues/79).
