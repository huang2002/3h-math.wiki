# Vector

```ts
type Vector = number[];
type Vector2 = [number, number];
type Vector3 = [number, number, number];

namespace Vector {

    type VectorInitializer = (index: number) => number;

    /**
     * Create a vector of the given dimensions
     * initialized by provided initializer
     * (or filled with zero)
     */
    export const init: (dimension: number, initializer?: number | VectorInitializer) => number[];

    /**
     * Fill the given vector with provided value
     * @returns the given vector itself
     */
    export const fill: (vector: Vector, value: number) => Vector;

    /**
     * Clone the source vector
     */
    export const clone: (source: Vector, output?: Vector | null | undefined) => number[];

    /**
     * Returns the size(dimension) of the given vector
     */
    export const sizeOf: (vector: Vector) => number;

    export type ForEachCallback = (component: number, index: number, vector: Vector) => void;

    /**
     * Iterates each component of the given vector
     */
    export const forEach: (vector: Vector, callback: ForEachCallback) => void;

    export type MapCallback = (component: number, index: number, vector: Vector) => number;

    /**
     * Map the source vector into a new one
     */
    export const map: (source: Vector, callback: MapCallback, output?: Vector | null | undefined) => Vector;

    /**
     * Returns the source vector multiplied
     * by the given multiplier(scalar)
     */
    export const multiply: (source: Vector, multiplier: number, output?: Vector | null | undefined) => Vector;

    /**
     * Returns the source vector added the given scalar
     */
    export const plus: (source: Vector, addition: number, output?: Vector | null | undefined) => Vector;

    /**
     * Returns the norm of the given vector
     */
    export const norm: (vector: Vector) => number;

    /**
     * Returns the sum of the given vectors
     */
    export const sum: (vectors: Vector[], output?: Vector | null | undefined) => Vector;

    /**
     * Returns the substraction of the given vectors
     * (`result = v0 - v1 - v2 - ...`)
     */
    export const substraction: (vectors: Vector[], output?: Vector | null | undefined) => Vector;

    /**
     * Returns the dot product of the given vectors
     */
    export const dot: (v1: Vector, v2: Vector) => number;

    /**
     * Returns the cross product of the given vectors
     */
    export const cross: (v1: Vector, v2: Vector, output?: Vector3 | undefined) => number | Vector3;
}
```
