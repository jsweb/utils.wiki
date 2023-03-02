Functional module with useful methods to deal with strings.

# slugify

Transforms a string into a slug string, eligible for web URLs.

Normalizes the string by replacing spaces with dashes and special characters with simpler ASCII equivalents.

It is possible to transform the string into full lowercase or full uppercase by setting the `lower` or `upper` options.

```js
import { slugify } from '@jsweb/utils/modules/string'

const test = 'Hello World'

slugify(test) // 'Hello-World'
slugify(test, { lower: true }) // 'hello-world'
slugify(test, { upper: true }) // 'HELLO-WORLD'
```