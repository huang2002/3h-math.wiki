# Random

```ts
namespace Random {

    class Randomizer {

        /**
         * @param seed randomization seed (default: `Date.now()`)
         */
        constructor(seed?: number);

        /**
         * Randomization parameters
         */
        m: number;
        p: number;
        q: number;

        /**
         * Current random value
         */
        x: number;

        /**
         * Get next random value and save it in `this.x`
         * (This is usually used internally and the utility
         * methods declared below may be more useful)
         */
        next: () => number;

        /**
         * Get a random float number in [min, max)
         */
        float: (min: number, max: number) => number;

        /**
         * Get a random integer in [min, max)
         */
        integer: (min: number, max: number) => number;

        /**
         * Get a random boolean value
         */
        boolean: () => boolean;

        /**
         * Get a random string (consisting of 0-9, a-z and A-Z)
         */
        string: () => string;

        /**
         * Get a random element from the given array(`choices`)
         */
        choice: <T>(choices: T[]) => T;
    }
}
```
