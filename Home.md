<p align="center">
<img src="https://user-images.githubusercontent.com/154633/161513098-8a9d8e65-1769-4019-9a2a-377961f1fc59.png" />
</p>


**This project aims to be used by any e-commerce website to bootstrap a search experience powered by Algolia the fastest way possible.**

While you would still have to push your data to Algolia, the goal of Unified InstantSearch E-Commerce is to remove the need to implement front-end logic and be able to start using Algolia as quickly as possible.

## Table of contents

1. [Getting started](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Getting-started)
2. [Configuration options](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Configuration-options)
3. [Customizing the search UI](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Customizing-the-search-UI)
4. [Adjusting the styling](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Adjusting-the-styling)

## Project overview

As you customize Unified InstantSearch E-Commerce for your application, you will need to navigate the project. Here's a tour to understand what goes where, what to edit, and how.

### Technologies

Unified InstantSearch E-Commerce is a full JavaScript project, developed in [Preact](https://preactjs.com/) (a lightweight [React](https://reactjs.org/) alternative). The components are, therefore, written in React, and use [JSX](https://reactjs.org/docs/introducing-jsx.html) and React [Hooks](https://reactjs.org/docs/hooks-intro.html).

For search, Unified InstantSearch E-Commerce uses [React InstantSearch](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/react/).

Regarding styles, Unified InstantSearch E-Commerce uses [Sass](https://sass-lang.com/), a CSS superset, and pre-processor.

> **You don't need to include Preact or React in your website.** Unified InstantSearch E-Commerce is self-contained, and the generated files that you import in your website contain everything you need. It works everywhere, even if your website uses another UI library such as Vue or Angular, or no UI library at all.

### File structure

While the project contains many files, the only place you need to be concerned about is the [`src/`](https://github.com/algolia/unified-instantsearch-ecommerce/tree/master/src) directory. This is where the sources of the project live, including components, styles, and global configuration. In most cases, you won't need to touch anything else.

#### Configuration

You can configure the project in the [`src/config/`](https://github.com/algolia/unified-instantsearch-ecommerce/tree/master/src/config) directory. Unless you need to tweak the components and styles, **this is the only place where you'll need to make edits**.

The [`src/config/settings.js`](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/config/settings.js) file lets you tailor the project to your needs. To learn more about how to configure it, head over to the [configuration options](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Configuration-options).

> Read more on [configuration options](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Configuration-options)

#### Components

The entry point of the project is [`src/settings.js`](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/settings.js), which sets up the routing and renders the application that lives in [`src/App.js`](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/App.js).

All React components live under [`src/components/`](https://github.com/algolia/unified-instantsearch-ecommerce/tree/master/src/components). Each custom component comes with its own, colocated Sass stylesheet. It makes it easier to find and edit styles for a given component, or remove associated styles when deleting a custom component.

> Read more on [customizing the search UI](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Customizing-the-search-UI)

#### Styles

The styles are organized in several layers:

* [Styling resets](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/reset.scss), scoped to the `.uni-Container` selector.
* [Application-level styles](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/App.scss), typically for Unified InstantSearch E-Commerce elements.
* A [theme](https://github.com/algolia/unified-instantsearch-ecommerce/blob/master/src/theme.scss) for React InstantSearch widgets.
* [Component-specific styles](https://github.com/algolia/unified-instantsearch-ecommerce/tree/master/src/components).

JavaScript files import stylesheets as dependencies. Since custom components import their associated stylesheets, you won't import unused CSS when you don't use a custom component.

> Read more on [adjusting styles](https://github.com/algolia/unified-instantsearch-ecommerce/wiki/Adjusting-the-styling)