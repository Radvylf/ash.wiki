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

Rational power takes an integer or float for its first argument. This determines the type of the output.