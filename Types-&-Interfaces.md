Here all types & interfaces that are available to the user are documented, so all types & interfaces that aren't exported will **not** be discussed here. <br>
(For contributors: These are the types exported in `types.ts` with different names).

## Contents

- [`ValidatorResult`](#validatorresult)
- [`KropkiDot`](#kropkidot)

## ValidatorResult

**Is an:** `interface`

**Purpose:** <br>
This will be the format that you get back after calling the `.build()`-method on a herbdoku instance.

**Properties:** <br>
```js
interface ValidatorResultTotal {
  /**
   * Contains true when all issued checks are found valid.
   */
  isValid: boolean;
  /**
   * Contains all returned messages, like warnings, errors and further information.
   */
  messages: string[];
  /**
   * Contains all (unique) **indexes** that are found invalid by one or more of the issued checks.
   */
  invalidIndexes: number[];
}
```

**Example:** <br>
```js
const herbdoku = new Herbdoku("452891763391627854687435912716582439529314687834976521148753296973268145265149378");
const validatorResult = herbdoku.validateDefault().build();
console.log(validatorResult);
```

**Related:** <br>
- The [`.build()`-method](https://github.com/HvdW144/herbdoku-validator/wiki/Herbdoku-instance-and-methods#the-build-method)

## KropkiDot

**Is an:** `interface`

**Purpose:** <br>
Should contain all the information to be able to validate a kropki dot when using `.validateKropki()`-method on a herbdoku instance.

**Properties:** <br>
```js
interface KropkiDot {
  /**
   * The first index of the kropki dot. The first cell that touches the dot.
   */
  x1: number;
  /**
   * The second index of the kropki dot. The second cell that touches the dot.
   */
  x2: number;
  /**
   * The value of the kropki dot.
   * For white kropki, the difference between the two values should be this value, default is 1.
   * For black kropki, the two values should be in a ratio of this value, default is 2.
   */
  kropkiValue?: number;
  /**
   * The type of the kropki dot. Can be either `"white" (0)` or `"black" (1)`.
   */
  kropkiType: "white" | "black" | 0 | 1;
}
```

**Related:** <br>
- The `.validateKropki`-method

**Example:** <br>
```js
const herbdoku = new Herbdoku("1234341221434321", 4);
const kropkiDot: KropkiDot = {
  x1: 5,
  x2: 6,
  kropkiValue: 3,
  kropkiType: "white",
};
const result = herbdoku.validateKropki([kropkiDot]).build();
console.log(result);
```

<!-- NEW ENTRY TEMPLATE
## <type-name>

**Is an:** `type/interface`

**Purpose:** <br>

**Properties:** <br>
```js
```

**Example:** <br>
```js
```

**Related:** <br>
-->