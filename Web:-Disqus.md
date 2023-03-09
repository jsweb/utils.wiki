A helpful shorthand method to install a Disqus comments component on a web page.

You will need to create a website instance on the Disqus service and then just use this simple method to get the widget working on your page instead of the ugly one documented by Disqus.

And, by using this method you get some bonus features.

# comments

This is a simple function to call with the config for your comments widget.

It receives an argument with a custom config interface not only for Disqus setup but also for some bonus features in this implementation.

And it returns a custom object for further access to some of the features.

`comments(setup: CommentsConfig): Comments`

## CommentsConfig

```ts
interface CommentsConfig {
  selector: string
  disqus: DisqusConfig
  delay?: number
  onEnter?: boolean
}
```

It is a simple literal object (key:value) expecting:

* **selector**: DOM/CSS selector of the container element which will render the comments widget.
* **disqus**: an object with the config for your Disqus site setup.
* **delay**: an optional numeric value representing a delay in milliseconds for the widget rendering (if you want to not overload your page loading).
* **onEnter**: optional boolean to set up the widget to render only when the user scrolls the page into the container element (if true, this config replaces the delay).

### DisqusConfig

```ts
interface DisqusConfig {
  site: string
  url: string
  identifier: string
  title?: string
  shortname?: string
  category_id?: string
}
```

It is a simple literal object (key:value) expecting:

* **site**: the site name on your Disqus dashboard setup.
* **url**: the webpage URL. It is not picked automatically inside the method due to SEO reasons, so you need to fill it out here.
* **identifier**: a unique identifier for the page where the widget is rendering and receiving comments.
* **title**: optional title for the webpage.
* **shortname**: optional shortname for the page.
* **category_id**: optional category id for the topic of your comments.

```js
import { comments } from '@jsweb/utils/web/disqus'

const 
`
``