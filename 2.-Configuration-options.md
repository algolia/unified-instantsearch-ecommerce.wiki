The [`src/config/index.js`](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/config/index.js) file describes the available options supported by Unified InstantSearch E-Commerce.

## `appId`

> `string` | required

Your Algolia Application ID ([find it on your Algolia account](https://www.algolia.com/api-keys)).

## `apiKey`

> `string` | required

Your Algolia Search-Only API key ([find it on your Algolia account](https://www.algolia.com/api-keys)).

## `index`

> `object` | required

Your Algolia index settings:

| Key | Type | Description |
| --- | --- | --- |
| `indexName` | `string` | Your Algolia index name. |
| `searchParameters` | [`SearchParameters`](https://www.algolia.com/doc/api-reference/search-api-parameters/) | The [search parameters](https://www.algolia.com/doc/api-reference/search-api-parameters/) to use. |

## `suggestionsIndex`

> `object`

Your Algolia [Query Suggestions](https://www.algolia.com/doc/guides/getting-insights-and-analytics/leveraging-analytics-data/query-suggestions/) index:

| Key | Type | Description |
| --- | --- | --- |
| `indexName` | `string` | Your Algolia index name. |
| `searchParameters` | [`SearchParameters`](https://www.algolia.com/doc/api-reference/search-api-parameters/) | The [search parameters](https://www.algolia.com/doc/api-reference/search-api-parameters/) to use. |

The Query Suggestions index is used to display suggestions below the search box and in the "no results" page.

Make sure you have access to Query Suggestions on your [Algolia plan](https://www.algolia.com/pricing/).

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

## `setUserToken`

> `(setToken: (userToken: string) => void) => void`

Function to set the [`userToken`](https://www.algolia.com/doc/api-reference/api-parameters/userToken/) to allow [Personalization](https://www.algolia.com/doc/guides/getting-insights-and-analytics/personalization/what-is-personalization/).

Make sure you have access to Personalization on your [Algolia plan](https://www.algolia.com/pricing/).

**Example:**

```js
const config = {
  // ...
  setUserToken(setToken) {
    // Assuming you store the `userToken` in a global variable
    setToken(window.ALGOLIA_USER_TOKEN);
    // Or if you store the `userToken` in an external API
    fetchTokenAsynchronously().then(({ token }) => setToken(token));
  },
};
```

## `googleAnalytics`

> `boolean`

Whether to send events to [Google Analytics](https://analytics.google.com/) when queries are triggered.

It assumes that the global Google Analytics object `ga` is available on `window`.

## `refinements`

See [Refinements](#refinements-1).

## `sorts`

See [Sorting](#sorting).

## `styles`

See [Customizing breakpoints](#customizing-breakpoints).