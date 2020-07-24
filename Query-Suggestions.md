[Query Suggestions](https://www.algolia.com/doc/guides/getting-insights-and-analytics/leveraging-analytics-data/query-suggestions/) let you display a list of relevant queries that your users can select from as they type.

## `suggestionsIndex`

> `object`

Your Algolia Query Suggestions index:

| Key | Type | Description |
| --- | --- | --- |
| `indexName` | `string` | Your Algolia index name. |
| `searchParameters` | [`SearchParameters`](https://www.algolia.com/doc/api-reference/search-api-parameters/) | The [search parameters](https://www.algolia.com/doc/api-reference/search-api-parameters/) to use. |

**Example:**

```js
const config = {
  // ...
  suggestionsIndex: {
    indexName: 'instant_search_demo_query_suggestions',
    searchParameters: {
      hitsPerPage: 6,
    },
  },
};
```

The Query Suggestions index is used to display suggestions below the search box and in the "no results" page.

Make sure you have access to Query Suggestions on your [Algolia plan](https://www.algolia.com/pricing/).