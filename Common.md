# Common

```ts
/**
 * Common utilities.
 */
namespace Common {

    /**
     * Whether to check input data.
     * (Validation can be disabled to improve performance
     * at the cost of potential errors.)
     * @default true
     */
    let checkInput: boolean;

    /**
     * Type of array initializers.
     */
    type ArrayInitializer<T> = (_: void, index: number) => T;

    /**
     * Create an array of the given length and
     * initialize each element using provided initializer.
     */
    const createArray: <T>(length: number, initializer: ArrayInitializer<T>) => T[];

    /**
     * Assert that the given two dimensions are equal.
     */
    const assertSameDimension: (d1: number, d2: number) => void;

    /**
     * Asserts that the given dimension is valid.
     */
    const validateDimension: (dimension: number) => void;
}
```
