The configuration file lets you customize the search UI: what refinements to display, what sorting strategy to use, etc.

## Refinements

A refinement acts as a search filter on the search UI's left panel. The order of each refinement follows the declaration order in the configuration file.

Each refinement object contains the following properties:

| Key | Type | Description | Preview |
| --- | --- | --- | --- |
| `type` | `"list" \| "category" \| "hierarchical" \| "slider"` | The type of the refinement. | N/A |
| `header` | `string` | The content to display in the refinement panel header. | ![](.github/screenshots/refinement-header.png) |
| `label` | `string` | The label to display in the active refinements. | ![Label preview](.github/screenshots/refinement-label.png) |
| `options` | `object` | The refinement options forwarded to the InstantSearch widget | N/A |

> You need to add the attributes that you provide to the refinements' options as [attributes for faceting](https://www.algolia.com/doc/guides/managing-results/refine-results/faceting/how-to/declaring-attributes-for-faceting/), either on the [Algolia dashboard](https://www.algolia.com/explorer/display/) or using [`attributesForFaceting`](https://www.algolia.com/doc/api-reference/api-parameters/attributesForFaceting/) with the Algolia API.

**Example:**

```js
const config = {
  // ...
  refinements: [
    {
      {
      type: 'list',
      header: 'Brands',
      label: 'Brand',
      options: {
        attribute: 'brand',
      },
    },
  ]
}
```

### Hierarchical <!-- omit in toc -->

| Preview |  |
| --- | --- |
| ![Hierarchical preview](.github/screenshots/refinement-hierarchical.png) | The hierarchical refinement creates a navigation based on a hierarchy of facet attributes. It is commonly used for categories with subcategories. |

#### Record schema <!-- omit in toc -->

The records to use in the hierarchical menu must follow this structure:

```json
[
  {
    "objectID": "321432",
    "name": "lemon",
    "categories.lvl0": "products",
    "categories.lvl1": "products > fruits"
  },
  {
    "objectID": "8976987",
    "name": "orange",
    "categories.lvl0": "products",
    "categories.lvl1": "products > fruits"
  }
]
```

You can also provide more than one path for each level:

```json
[
  {
    "objectID": "321432",
    "name": "lemon",
    "categories.lvl0": ["products", "goods"],
    "categories.lvl1": ["products > fruits", "goods > to eat"]
  }
]
```

#### Options <!-- omit in toc -->

| Key | Type | Description |
| --- | --- | --- |
| `type` | `"hierarchical"` | The type of the refinement. |
| `header` | `string` | The content to display in the refinement panel header. |
| `label` | `string` | The label to display in the active refinements. |
| `options` | `object` | The [options forwarded to the `HierarchicalMenu` InstantSearch widget](https://www.algolia.com/doc/api-reference/widgets/hierarchical-menu/react/#props). |

**Example:**

```js
const config = {
  // ...
  refinements: [
    {
      type: 'hierarchical',
      header: 'Categories',
      label: 'Category',
      options: {
        attributes: [
          'hierarchicalCategories.lvl0',
          'hierarchicalCategories.lvl1',
        ],
        limit: 6,
        showMore: true,
      },
    },
  ],
};
```

### Category <!-- omit in toc -->

| Preview |  |
| --- | --- |
| ![Category preview](.github/screenshots/refinement-category.png) | The category refinement displays a menu that lets the user choose a single value for a specific attribute. |

#### Options <!-- omit in toc -->

| Key | Type | Description |
| --- | --- | --- |
| `type` | `"category"` | The type of the refinement. |
| `header` | `string` | The content to display in the refinement panel header. |
| `label` | `string` | The label to display in the active refinements. |
| `options` | `object` | The [options forwarded to the `Menu` InstantSearch widget](https://www.algolia.com/doc/api-reference/widgets/menu/react/#props). |

**Example:**

```js
const config = {
  // ...
  refinements: [
    {
      type: 'category',
      header: 'Categories',
      label: 'Category',
      options: {
        attribute: 'category',
        limit: 6,
        showMore: true,
      },
    },
  ],
};
```

### List <!-- omit in toc -->

| Preview |  |
| --- | --- |
| ![List preview](.github/screenshots/refinement-list.png) | The list refinement displays a list that lets the user choose multiple values for a specific attribute. |

#### Options <!-- omit in toc -->

| Key | Type | Description |
| --- | --- | --- |
| `type` | `"list"` | The type of the refinement. |
| `header` | `string` | The content to display in the refinement panel header. |
| `label` | `string` | The label to display in the active refinements. |
| `options` | `object` | The [options forwarded to the `RefinementList` InstantSearch widget](https://www.algolia.com/doc/api-reference/widgets/refinement-list/react/#props). |

**Example:**

```js
const config = {
  // ...
  refinements: [
    {
      type: 'list',
      header: 'Brands',
      label: 'Brand',
      options: {
        attribute: 'brand',
        searchable: true,
        showMore: true,
        limit: 6,
      },
    },
  ],
};
```

### Slider <!-- omit in toc -->

| Preview |  |
| --- | --- |
| ![Slider preview](.github/screenshots/refinement-slider.png) | The slider refinement provides a user-friendly way to filter the results based on a single numeric range. |

#### Record schema <!-- omit in toc -->

The values inside `attribute` **must be numbers, not strings**.

#### Options <!-- omit in toc -->

| Key | Type | Description |
| --- | --- | --- |
| `type` | `"slider"` | The type of the refinement. |
| `header` | `string` | The content to display in the refinement panel header. |
| `label` | `string` | The label to display in the active refinements. |
| `options` | `RefinementOptions` | The options of the refinement. |

#### RefinementOptions <!-- omit in toc -->

| Name | Type | Description |
| --- | --- | --- |
| `transformValue` | `(value: number) => ReactNode` | Function to transform the minimum and maximum displayed values. |

**Example:**

```js
const config = {
  // ...
  refinements: [
    {
      type: 'slider',
      header: 'Price',
      label: 'Price',
      options: {
        attribute: 'price',
        transformValue: (value) => (
          <>
            <span className="uni-Hit-Currency">$</span>
            {value}
          </>
        ),
      },
    },
  ],
};
```

## Sorting

The `sorts` configuration displays a list of indices, allowing a user to change the way hits are sorted (with [replica indices](https://www.algolia.com/doc/guides/sending-and-managing-data/manage-your-indices/#replicating-an-index)).

You must define all indices that you pass as replicas of the main index.

| Key     | Type     | Description                         |
| ------- | -------- | ----------------------------------- |
| `label` | `string` | The label to display for the index. |
| `value` | `string` | The Algolia index name to target.   |

**Example:**

```js
const config = {
  // ...
  sorts: [
    {
      label: 'Featured',
      value: 'instant_search',
    },
    {
      label: 'Price ascending',
      value: 'instant_search_price_asc',
    },
    {
      label: 'Price descending',
      value: 'instant_search_price_desc',
    },
  ],
};
```