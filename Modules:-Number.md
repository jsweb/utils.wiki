Useful methods to deal with numbers.

# numberFormat

Formats a given number to a localized string.

It requires two arguments: number and locale. You can also pass in a third argument to set up the decimal length.

```js
import { numberFormat } from '@jsweb/utils/modules/number'

const number = 1234567.89
const br = numberFormat(number, 'pt-BR') // 1.234.568
const en = numberFormat(number, 'en-US') // 1,234,568
const fr = numberFormat(number, 'fr-FR') // 1 234 568
const decimals = numberFormat(number, 'pt-BR', 2) // 1.234.567,89
```

# currencyFormat

Formats a given number to a localized currency string.

It requires three arguments: number, locale, and currency. You can also pass in a fourth argument to set up the decimal length.

```js
import { currencyFormat } from '@jsweb/utils/modules/number'

const number = 1234567.89
const br = currencyFormat(number, 'pt-BR', 'BRL') // R$ 1.234.567,89
const en = currencyFormat(number, 'en-US', 'USD') // $1,234,567.89
const fr = currencyFormat(number, 'fr-FR', 'EUR') // 1 234 567,89 €
```

# isBetween

Checks if a given number is between two other numbers (inclusive).

```js
import { isBetween } from '@jsweb/utils/modules/number'

const check = isBetween(256, 128, 512) // true
```