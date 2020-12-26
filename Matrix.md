# Matrix

```ts
type Matrix = number[][];

namespace Matrix {

    type MatrixInitializer = (i: number, j: number) => number;

    /**
     * Create a matrix of `m` rows and `n` columns
     * initialized by provided initializer
     * (or filled with zero)
     */
    export const init: (m: number, n: number, initializer?: number | MatrixInitializer) => number[][];

    /**
     * Fill the given matrix with provided value
     * @returns the given matrix itself
     */
    export const fill: (matrix: Matrix, value: number) => Matrix;

    /**
     * Create an identity matrix of the given dimension
     */
    export const identity: (dimension: number, output?: Matrix | null | undefined) => Matrix;

    /**
     * Clone the source matrix
     */
    export const clone: (source: Matrix, output?: Matrix | null | undefined) => Matrix;

    /**
     * Stack the given matrices vertically
     */
    export const vstack: (matrices: Matrix[], output?: Matrix | undefined) => Matrix;

    /**
     * Stack the given matrices horizontally
     */
    export const hstack: (matrices: Matrix[], output?: Matrix | undefined) => Matrix;

    /**
     * Returns the dimensions of the given matrix
     */
    export const sizeOf: (matrix: Matrix, output?: Vector2 | null | undefined) => Vector2;

    export type ForEachCallback = (element: number, i: number, j: number, matrix: Matrix) => void;

    /**
     * Iterates each component of the given matrix
     */
    export const forEach: (matrix: Matrix, callback: ForEachCallback) => void;

    export type MapCallback = (element: number, i: number, j: number, matrix: Matrix) => number;

    /**
     * Map the source matrix into a new one
     */
    export const map: (source: Matrix, callback: MapCallback, output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the source matrix multiplied
     * by the given multiplier(scalar)
     */
    export const multiply: (source: Matrix, multiplier: number, output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the source matrix added the given scalar
     */
    export const plus: (source: Matrix, addition: number, output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the matrix multiplication result of `m1 * m2`
     */
    export const matmul: (m1: Matrix, m2: Matrix, output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the sum of the given matrices
     * (element-wise addition)
     */
    export const sum: (matrices: Matrix[], output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the substraction of the given matrices
     * (element-wise substraction; `result = m0 - m1 - m2 - ...`)
     */
    export const substraction: (matrices: Matrix[], output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the transpose of the source matrix
     */
    export const transpose: (source: Matrix, output?: Matrix | null | undefined) => Matrix;

    /**
     * Returns the result of the corresponding determinant of the matrix
     */
    export const det: (matrix: Matrix) => number;

    /**
     * Get the reduced row echelon form of the given matrix
     * (using Gauss-Jordan elimination)
     */
    export const RREF: (source: Matrix, output?: Matrix | undefined) => Matrix;

    /**
     * Returns the inverse matrix of the source matrix
     * (returns `null` if the inverse matrix doesn't exist)
     */
    export const inv: (source: Matrix, output?: Matrix | undefined) => Matrix | null;

    /**
     * Get the diagonal of the given matrix
     */
    export const diag: (matrix: Matrix, output?: Vector | undefined) => any[];
}
```
