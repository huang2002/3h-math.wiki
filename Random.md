# Random

```ts
/**
 * Randomization-related APIs.
 */
namespace Random {

    /**
     * Class of randomizers.
     */
    class Randomizer {

        /**
         * Constructor of {@link Randomizer}.
         * (Default seed: `Date.now()`)
         */
        constructor(seed?: number);

        /**
         * Randomization parameter `m`.
         */
        m: number;

        /**
         * Randomization parameter `p`.
         */
        p: number;

        /**
         * Randomization parameter `q`.
         */
        q: number;

        /**
         * Current value.
         */
        x: number;

        /**
         * Get next random value and save it in `this.x`.
         * (This is usually used internally and the utility
         * methods declared below may be more useful.)
         */
        next(): number;

        /**
         * Get a random float number in range [min, max).
         */
        float(min: number, max: number): number;

        /**
         * Get a random integer in range [min, max).
         */
        integer(min: number, max: number): number;

        /**
         * Get a random boolean value.
         */
        boolean(): boolean;

        /**
         * Get a random string. (consisting of 0-9, a-z and A-Z)
         */
        string(): string;

        /**
         * Get a random element from the given array.
         */
        choice<T>(choices: T[]): T;
    }
}
```
