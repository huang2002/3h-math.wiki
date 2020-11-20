# Utils

```ts
namespace Utils {

    type ArrayInitializer<T> = (_: void, index: number) => T;

    /**
     * Create an array of the given length and initializes
     * each element using provided initializer
     */
    const createArray: <T>(length: number, initializer: ArrayInitializer<T>) => T[];

    /**
     *  Asserts that the given two dimensions are equal
     */
    const assertSameDimension: (d1: number, d2: number) => void;

    /**
     *  Asserts that the given dimension is valid
     */
    const validateDimension: (d: number) => void;
}
```
