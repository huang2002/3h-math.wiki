# Matrix

```ts
/**
 * Type of matrices.
 */
type Matrix = number[][];

/**
 * Matrix-related APIs.
 */
namespace Matrix {

    /**
     * Type of matrix element initializers.
     */
    type MatrixInitializer = (i: number, j: number) => number;

    /**
     * Create a matrix with specific rows and columns
     * and initialize it using the given initializer.
     * (Default initializer: `0`.)
     */
    const init: (rows: number, columns: number, initializer?: number | MatrixInitializer) => Matrix;

    /**
     * Fill the given matrix with specific value.
     * @returns The given matrix itself.
     */
    const fill: <T extends Matrix>(matrix: T, value: number) => T;

    /**
     * Create an identity matrix of specific dimension.
     */
    const identity: (dimension: number, output?: Matrix | null | undefined) => Matrix;

    /**
     * Clone the source matrix.
     */
    const clone: <OutputType extends Matrix = Matrix>(source: Matrix, output?: OutputType | null | undefined) => OutputType;

    /**
     * Stack the given matrices vertically.
     */
    const vstack: <OutputType extends Matrix = Matrix>(matrices: Matrix[], output?: OutputType | null | undefined) => OutputType;

    /**
     * Stack the given matrices horizontally.
     */
    const hstack: <OutputType extends Matrix = Matrix>(matrices: Matrix[], output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the dimensions of the given matrix.
     */
    const sizeOf: <OutputType extends Vector2 = Vector2>(matrix: Matrix, output?: OutputType | null | undefined) => OutputType;

    /**
     * Type of callbacks for `Matrix.forEach`.
     */
    type ForEachCallback<SourceType extends Matrix> = (element: number, rowIndex: number, columnIndex: number, matrix: SourceType) => void;

    /**
     * Iterate each element of the given matrix.
     */
    const forEach: <SourceType extends Matrix>(matrix: SourceType, callback: ForEachCallback<SourceType>) => void;

    /**
     * Type of callbacks for `Matrix.map`.
     */
    type MapCallback<SourceType extends Matrix> = (element: number, rowIndex: number, columnIndex: number, matrix: SourceType) => number;

    /**
     * Map the source matrix into a new one.
     */
    const map: <SourceType extends Matrix, OutputType extends Matrix = Matrix>(source: SourceType, callback: MapCallback<SourceType>, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the result of the source matrix
     * multiplies the given scalar. (element-wise)
     */
    const multiply: <OutputType extends Matrix = Matrix>(source: Matrix, multiplier: number, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the result of the source matrix
     * adds the given scalar. (element-wise)
     */
    const plus: <OutputType extends Matrix = Matrix>(source: Matrix, addition: number, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the matrix multiplication result of `m1 * m2`.
     */
    const matmul: <OutputType extends Matrix = Matrix>(m1: Matrix, m2: Matrix, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the sum of the given matrices.
     * (element-wise addition)
     */
    const sum: <OutputType extends Matrix = Matrix>(matrices: Matrix[], output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the substraction of the given matrices.
     * (element-wise substraction; `result = m0 - m1 - m2 - ...`)
     */
    const substraction: <OutputType extends Matrix = Matrix>(matrices: Matrix[], output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the transpose of the source matrix.
     */
    const transpose: <OutputType extends Matrix = Matrix>(source: Matrix, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the result of determinant of the given matrix.
     */
    const det: (matrix: Matrix) => number;

    /**
     * Get the reduced row echelon form of the given matrix.
     * (using Gauss-Jordan elimination)
     */
    const RREF: <OutputType extends Matrix = Matrix>(source: Matrix, output?: OutputType | null | undefined) => OutputType;

    /**
     * Returns the inverse of the source matrix.
     * (Returns `null` if the inverse matrix doesn't exist.)
     */
    const inv: <OutputType extends Matrix = Matrix>(source: Matrix, output?: OutputType | null | undefined) => OutputType | null;

    /**
     * Get the diagonal of the given matrix.
     */
    const diag: <OutputType extends Vector = Vector>(matrix: Matrix, output?: OutputType | null | undefined) => OutputType;
}
```
