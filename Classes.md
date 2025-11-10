# Enum\<T>

## Constructor

| Constructor |  |  |  |  |
| --- | --- | --- | --- | --- |
| Enum\<T> |  |  |  | * `Enum` 생성 |
|  | value | `T` | `require` | * `Enum`객체 고유 값 |

---

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| value | `T` \| `null` | `readonly` | * `Enum`객체 고유 값 |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| valueOf\<T> |  | `Enum<T>` |  | * `value`를 고유 값으로 가지는 `Enum`객체를 반환한다. |
|  | value | `T` | `require` | * `Enum`객체 고유 값 |
| values\<T> |  | `Generator<Enum<T>, void, unknown>` |  | * `Enum`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |