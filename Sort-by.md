Algolia sorts search results by relevance, using its ranking formula. Yet, you can provide several sorting options based on a specific attribute (e.g., descending price) using [replica indices](https://www.algolia.com/doc/guides/sending-and-managing-data/manage-your-indices/#replicating-an-index).

The `sorts` configuration lets you display a list of sorting options (via replica indices), allowing users to change the way hits are sorted.

Note that all indices you add must be replicas of the main index you defined as your [`indexName`](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Base-configuration#index).

## `sorts`

> `object[]`

A list of sorting options:

| Key     | Type     | Description                         |
| ------- | -------- | ----------------------------------- |
| `label` | `string` | The label to display for the index. |
| `value` | `string` | The Algolia index name to target.   |

**Example with two additional sortings:**

```js
const config = {
  // ...
  sorts: [
    {
      label: 'Relevance',
      value: 'instant_search',
    },
    {
      label: 'Best price',
      value: 'instant_search_price_asc',
    },
    {
      label: 'Best rating',
      value: 'instant_search_rating_desc',
    },
  ],
};
```

**Example with no additional sorting:**

```js
const config = {
  // ...
  sorts: [],
};
```