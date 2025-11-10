# @nuka9510/simple-enum - Wiki

* simple enum util class

---

## Install

```shell
npm i @nuka9510/simple-enum
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum@latest/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum@<specific-version>/dist/esm/index.min.mjs" }
  }
</script>
```

---

## Usage

* js

```js
simpleEnum.Enum;
```

* mjs

```js
import { Enum } from "@nuka9510/simple-enum";
```

* cjs

```js
const simpleEnum = require('@nuka9510/simple-enum');

simpleEnum.Enum;
```

---

## [Classes](https://github.com/nuka9510/simple-enum/wiki/Classes)

* **[Enum\<T>](https://github.com/nuka9510/simple-enum/wiki/Classes#enumt)**
  * [Constructor](https://github.com/nuka9510/simple-enum/wiki/Classes#constructor)
  * [Instance properties](https://github.com/nuka9510/simple-enum/wiki/Classes#instance-properties)
  * [Static methods](https://github.com/nuka9510/simple-enum/wiki/Classes#static-methods)

---

## Example

```
┌── js
│  └── case_1.mjs
└── view
   └── case_1.html
```

* `js/case_1.mjs`

```js
import { Enum } from "@nuka9510/simple-enum";

class TestEnum extends Enum {
  static #A = new TestEnum('A');

  static #B = new TestEnum('B');

  static get A() { return TestEnum.#A; }

  static get B() { return TestEnum.#B; }

  constructor(value) { super(value); }
}

const e = TestEnum.valueOf('A');

switch (e) {
  case TestEnum.A: console.log('A', e.value, TestEnum.A.value); break;
  case TestEnum.B: console.log('B', e.value, TestEnum.B.value); break;
}
```

* `view/case_1.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
</body>
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-enum/dist/esm/index.min.mjs" }
  }
</script>
<script src="../js/case_1.mjs" type="module"></script>
</html>
```