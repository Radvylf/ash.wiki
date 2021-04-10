## `↑`

Dyadic. The `↑` operator has two purposes:

- **Float power:** Takes two floats, and takes `N_0` to the power of `N_1`
- **Remove item:** Takes a string or array, and removes a character or item

This operator can be referenced with `\fp\` or `\ri\`.

**Details:**

Float power takes an integer or float for its first argument, and casts it to a float. For its second argument, it takes either an integer, float, or string, which are cast to a float, or an array, in which case recursive vectorization is performed. Float power will ignore the sign of the first number. Here is a table for the results of float power, where `n` is any number between those on either side (with negative signs for clarity). The number on the left is the first input. A `...` represents the normal result of the operation.

|           | `-Inf` |  `-n`  |  `-0`  |   `0`  |   `n`  |  `Inf` |
|----------:|:------:|:------:|:------:|:------:|:------:|:------:|
|   **`0`** | `Inf`  | `Inf`  | `1`    | `1`    | `0`    | `0`    |
|   **`n`** | `Inf`  | `...`  | `1`    | `1`    | `...`  | `0`    |
|   **`1`** | `1`    | `1`    | `1`    | `1`    | `1`    | `1`    |
|   **`n`** | `0`    | `...`  | `1`    | `1`    | `...`  | `Inf`  |
| **`Inf`** | `0`    | `0`    | `1`    | `1`    | `Inf`  | `Inf`  |

Remove item takes a string or array for its first argument. For its second argument, it takes an integer, float, or string, which are cast to an integer, or an array of indices, in which case each item is cast to an integer (shallowly) and items at all indices in the list are removed simultaneously.

## `↓`

Triadic. The `↓` operator has two purposes:

- **Rational power:** Takes a number, a numerator, and a denominator, and raises the first number to a fractional power
- **Insert:** Takes a string or array, and inserts a substring or individual item

This operator can be referenced with `\rp\` or `\ii\`.

**Details:**

Rational power takes an integer or float for its first argument. It also takes two integers as the numerator and denominator. These can be recursively vectorized. This operator is a shorthand for `QP`.

Insert takes a string or array for its first argument. For its second argument, it takes an integer, float, or string, which are cast to an integer, or an array of indices, in which case each item is cast to an integer (shallowly) and items are inserted at all indicies simultaneously.

## `←`

Dyadic. The `←` operator has two purposes:

- **Range `[n, n)`:** Takes two numbers, and returns a range between them
- **Prepend:** Takes a string or array, and prepends a substring or item

This operator can be referenced with `\rn\` or `\pi\`.

**Details:**

Range `[n, n)` takes an integer or float for both arguments. If they are different number types, both are cast to floats. If the second input is an array, this operator will recursively vectorize.

Prepend takes a string or array as its first argument. If the first argument is a string, the second argument is cast to a string and inserted at the beginning of the first string. Otherwise, it is inserted at the beginning of the array unaffected.

## `→`

Dyadic. The `→` operator has two purposes:

- **Range `[n, n]`:** Takes two numbers, and returns a range between them
- **Prepend:** Takes a string or array, and appends a substring or item

This operator can be referenced with `\rni\` or `\ai\`.

**Details:**

Range `[n, n]` takes an integer or float for both arguments. If they are different number types, both are cast to floats. If the second input is an array, this operator will recursively vectorize.

Append takes a string or array as its first argument. If the first argument is a string, the second argument is cast to a string and appended to the first string. Otherwise, it is inserted after the final item of the array unaffected.

## `

unfinished