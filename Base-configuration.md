**This is the starting point of your project.**

These options are necessary to integrate Unified InstantSearch E-commerce in your website, and wire it with your Algolia index.

## `appId`

> `string` | required

Your Algolia Application ID ([find it on your Algolia account](https://www.algolia.com/api-keys)).

## `searchApiKey`

> `string` | required

Your Algolia search-only API key ([find it on your Algolia account](https://www.algolia.com/api-keys)).

## `index`

> `object` | required

Your Algolia index settings:

| Key | Type | Description |
| --- | --- | --- |
| `indexName` | `string` | Your Algolia index name. |
| `searchParameters` | [`SearchParameters`](https://www.algolia.com/doc/api-reference/search-api-parameters/) | The [search parameters](https://www.algolia.com/doc/api-reference/search-api-parameters/) to use. |

## `inputContainer`

> `string | HTMLElement` | required

The [CSS selector](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) or [HTML element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) that targets the DOM element to inject the search button into.

> This selector **must refer to a container** (e.g., `<div>`), not an `<input>`. Unified InstantSearch generates the `<input>` for you.

## `inputContent`

> `string | ReactNode` | required

The content to display in the search button.

## `keyboardShortcuts`

> `string[]`

The keyboard shortcuts to use to display the search overlay.

## `hitComponent`

> `(props: { hit: Hit, insights: Insights, view: "grid"|"list" }) => JSX.Element` | required

The hit component to display in the list of hits.

You have access to the following props:

| Prop | Type | Description |
| --- | --- | --- |
| `hit` | [`Hit`](https://www.algolia.com/doc/guides/building-search-ui/going-further/backend-search/in-depth/understanding-the-api-response/#hits) | The hit returned by Algolia. |
| `insights` | [`Insights`](https://www.algolia.com/doc/api-client/methods/insights/?language=javascript) | The Insights function, already bound to the `index`, `userToken`, `queryID`, `objectIDs` and `positions` so that you only have to specify the `eventName`. |
| `view` | `"grid" \| "list"` | The current view mode. |