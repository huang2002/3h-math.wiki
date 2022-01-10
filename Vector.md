# Vector

```ts
/**
 * Type of vectors.
 */
type Vector = number[];

/**
 * Type of 2D vectors.
 */
type Vector2 = [number, number];

/**
 * Type of 3D vectors.
 */
type Vector3 = [number, number, number];

/**
 * Vector-related APIs.
 */
namespace Vector {

    /**
     * Type of vector initializers.
     */
    type VectorInitializer = (index: number) => number;

    /**
     * Create a vector of the given dimensions
     * and initialize it using the given initializer.
     * (Default initializer: `0`.)
     */
    export const init: (dimension: number, initializer?: number | VectorInitializer) => Vector;

    /**
     * Fill the given vector with specific value.
     * @returns The given vector itself.
     */
    export const fill: <SourceType extends Vector>(vector: SourceType, value: number) => SourceType;

    /**
     * Clone the source vector.
     */
    export const clone: <OutputType extends Vector = Vector>(source: Vector, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the size(dimension) of the given vector.
     */
    export const sizeOf: (vector: Vector) => number;

    /**
     * Type of callbacks for `Vector.forEach`.
     */
    export type ForEachCallback<SourceType extends Vector> = (component: number, index: number, vector: SourceType) => void;

    /**
     * Iterates each component of the given vector.
     */
    export const forEach: <SourceType extends Vector>(vector: SourceType, callback: ForEachCallback<SourceType>) => void;

    /**
     * Type of callbacks for `Vector.map`.
     */
    export type MapCallback<SourceType extends Vector> = (component: number, index: number, vector: SourceType) => number;

    /**
     * Map the source vector into a new one.
     */
    export const map: <SourceType extends Vector, OutputType extends Vector = Vector>(source: SourceType, callback: MapCallback<SourceType>, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the result of the source vector
     * multiplies the given scalar. (component-wise)
     */
    export const multiply: <OutputType extends Vector = Vector>(source: Vector, multiplier: number, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the result of the source vector
     * adds the given scalar. (component-wise)
     */
    export const plus: <OutputType extends Vector = Vector>(source: Vector, addition: number, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the norm of the given vector.
     */
    export const norm: (vector: Vector) => number;

    /**
     * Returns the sum of the given vectors.
     */
    export const sum: <OutputType extends Vector = Vector>(vectors: Vector[], output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the substraction of the given vectors.
     * (`result = v0 - v1 - v2 - ...`)
     */
    export const substraction: <OutputType extends Vector = Vector>(vectors: Vector[], output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the dot product of the given two vectors.
     */
    export const dot: (v1: Vector, v2: Vector) => number;

    /**
     * Type of `Vector.cross`.
     */
    export interface Cross {
        (v1: Vector2, v2: Vector2, output?: null): number;
        <OutputType extends Vector3 = Vector3>(v1: Vector3, v2: Vector3, output?: OutputType | null): OutputType;
    }

    /**
     * Returns the cross product of the given two vectors.
     */
    export const cross: Cross;
}
```
