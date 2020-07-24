We provide you with ways to measure how your search is doing, and make search results more relevant for individual users by personalizing their experience based on a unique profile built over time.

## `googleAnalytics`

> `boolean`

Whether to send events to [Google Analytics](https://analytics.google.com/) when queries are triggered.

It assumes that you've already installed the [Google Analytics tag](https://developers.google.com/analytics/devguides/collection/analyticsjs) on your website, and that the global Google Analytics object `ga` is available on `window`.

## `setUserToken`

> `(setToken: (userToken: string) => void) => void`

A function to set the [`userToken`](https://www.algolia.com/doc/api-reference/api-parameters/userToken/) of the current user and allow [Personalization](https://www.algolia.com/doc/guides/getting-insights-and-analytics/personalization/what-is-personalization/).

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