The Herbdoku instance is the heart of this repository (duh). It is programmed in such a way that you can chain all the methods you need, with a `build()` at the end to get the final result. User Experience is the core of the story. It is focused on being as easy to use as possible. Hence, this wiki.

## Contents

- [`constructor`](#the-constructor)
- [`.build()`](#the-build-method)

## The `constructor`

**Purpose:** <br>
Initialize the herbdoku instance with a `sudokuString` to validate and a `gridSize`.

**Syntax:** <br>
```js
const herbdoku = new Herbdoku("1234341221434321", 4);
```

**Parameters:** <br>
- `sudokuString: string` A zero-based string representation of the sudoku grid, counting in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) (This means a sudoku with grid size 9 will have the indexes from 0 to 80).
- `gridSize: number = 9` The size of the sudoku grid (assuming sudoku grids are square). Defaults to 9.

**Related types:** <br>
None

**Example:** <br>
```js
const herbdoku = new Herbdoku("452891763391627854687435912716582439529314687834976521148753296973268145265149378");
const result = herbdoku.validateDefault().build();
console.log(result);
```

## The `build()`-method

**Purpose:** <br>
Call this method to finalize the validation, it will return a ValidationResult instead of the herbdoku instance.

**Syntax:** <br>
```js
herbdoku.build();
```

**Parameters:** <br>
None

**Related types:** <br>
- [ValidatorResult](https://github.com/HvdW144/herbdoku-validator/wiki/Types-&-Interfaces#validatorresult)

**Example:** <br>
```js
const herbdoku = new Herbdoku("1234341221434321", 4);
const result = herbdoku.validateDefault().build();
console.log(result);
```
<!-- NEW ENTRY TEMPLATE
## The `name()`-method

**Purpose:** <br>

**Syntax:** <br>
```js
```

**Parameters:** <br>

**Related types:** <br>

**Example:** <br>
```js
```
-->