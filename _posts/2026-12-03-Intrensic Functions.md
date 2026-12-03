---
title: "SIMD Programming with SSE Intrinsics"
date: 2026-12-03 00:00:00 +0530
categories: [Programming, C/C++, Performance Optimization]
image: assets/images/simd.png
tags: [simd, sse, intrinsics, m128, vectorization, parallel-processing, optimization, c, cpp]
---

---
title: "SIMD Programming with SSE Intrinsics"
date: 2026-12-03 00:00:00 +0530
categories: [Programming, C/C++, Performance Optimization]
image: assets/images/simd.png
tags: [simd, sse, intrinsics, m128, vectorization, parallel-processing, optimization, c, cpp]
---

# SIMD Programming with SSE Intrinsics

**SIMD (Single Instruction, Multiple Data)** is a parallel processing technique that allows a single CPU instruction to operate on multiple data elements simultaneously.

Instead of performing an operation on individual elements one at a time, SIMD processes multiple elements using a single vector instruction.

For example, adding two arrays of four floating-point numbers normally requires four separate addition operations. Using SIMD, all four additions can be performed simultaneously.

## 1. Understanding `__m128`

`__m128` is a 128-bit SIMD data type used by SSE (Streaming SIMD Extensions).

Since a single `float` occupies 32 bits:

\[
128 / 32 = 4 \text{ floats}
\]

Therefore, an `__m128` register can hold four 32-bit floating-point values.

For example:

```c
__m128 a = _mm_loadu_ps(A);
```

This loads four consecutive floating-point values from array `A` into a 128-bit SIMD register.

### Important SSE Intrinsics

| Intrinsic | Purpose |
|---|---|
| `_mm_loadu_ps()` | Loads four floats from unaligned memory |
| `_mm_load_ps()` | Loads four floats from 16-byte aligned memory |
| `_mm_add_ps()` | Adds four pairs of floats simultaneously |
| `_mm_storeu_ps()` | Stores four floats into unaligned memory |
| `_mm_store_ps()` | Stores four floats into 16-byte aligned memory |

The suffix `ps` stands for packed single-precision floating-point values.

## 2. SIMD Addition of Four Elements

Consider the following example:

```c
#include <stdio.h>
#include <immintrin.h>

int main() {
    float A[5] = {1, 2, 3, 4};
    float B[5] = {5, 6, 7, 8};
    float C[10];

    __m128 a = _mm_loadu_ps(A);
    __m128 b = _mm_loadu_ps(B);

    __m128 c = _mm_add_ps(a, b);

    _mm_storeu_ps(C, c);

    for (int i = 0; i < 4; i++) {
        printf("%f ", C[i]);
    }

    return 0;
}
```

**Execution:**

1. `_mm_loadu_ps(A)` loads four elements from array A.
2. `_mm_loadu_ps(B)` loads four elements from array B.
3. `_mm_add_ps(a, b)` performs four additions simultaneously.
4. `_mm_storeu_ps(C, c)` stores the four resulting values into array C.

The operation is equivalent to:

```text
A = [1, 2, 3, 4]
B = [5, 6, 7, 8]

C = [6, 8, 10, 12]
```

The important point is that one SIMD addition instruction performs four independent additions.

## 3. Processing an Entire Array Using SIMD

When an array contains more elements than a single SIMD register can hold, we can use a loop to process the array in chunks.

Consider two arrays containing eight elements each.

```c
#include <stdio.h>
#include <immintrin.h>

int main() {
    float A[8] = {1, 2, 3, 4, 5, 6, 7, 8};
    float B[8] = {9, 10, 11, 12, 13, 14, 15, 16};
    float C[8];

    for (int i = 0; i < 2; i++) {
        __m128 a = _mm_loadu_ps(&A[i * 4]);
        __m128 b = _mm_loadu_ps(&B[i * 4]);

        __m128 c = _mm_add_ps(a, b);

        _mm_storeu_ps(&C[i * 4], c);
    }

    for (int i = 0; i < 8; i++) {
        printf("%f ", C[i]);
    }

    return 0;
}
```

**How the loop works:**

Each iteration processes four elements because an `__m128` register holds four floats.

| Iteration | Starting Index | Elements Processed |
|---|---|---|
| 1 (`i = 0`) | 0 | A[0] to A[3] |
| 2 (`i = 1`) | 4 | A[4] to A[7] |

The expression `i * 4` determines the starting index of each SIMD chunk.

**First iteration:**

```text
A = [1, 2, 3, 4]
B = [9, 10, 11, 12]

C = [10, 12, 14, 16]
```

**Second iteration:**

```text
A = [5, 6, 7, 8]
B = [13, 14, 15, 16]

C = [18, 20, 22, 24]
```

Final output:

```text
10 12 14 16 18 20 22 24
```

## 4. Handling Remaining Elements (SIMD Tail Processing)

An important consideration when implementing SIMD is that the number of array elements may not always be divisible by the number of elements a SIMD register can hold.

For example, an `__m128` register processes four floats, but what happens when an array contains nine elements?

If we execute three SIMD iterations:

| Iteration | Starting Index | Elements Accessed |
|---|---|---|
| 1 | 0 | 0, 1, 2, 3 |
| 2 | 4 | 4, 5, 6, 7 |
| 3 | 8 | 8, 9, 10, 11 |

The third iteration attempts to access elements beyond the array boundary. This causes out-of-bounds memory access and undefined behavior.

### Solution: SIMD + Scalar Processing

We can process complete chunks using SIMD and handle the remaining elements using ordinary scalar operations.

```c
#include <stdio.h>
#include <immintrin.h>

int main() {
    float A[9] = {1, 2, 3, 4, 5, 6, 7, 8, 9};
    float B[9] = {9, 10, 11, 12, 13, 14, 15, 16, 17};
    float C[9];

    int i;

    // SIMD processing
    for (i = 0; i + 4 <= 9; i += 4) {
        __m128 a = _mm_loadu_ps(&A[i]);
        __m128 b = _mm_loadu_ps(&B[i]);

        __m128 c = _mm_add_ps(a, b);

        _mm_storeu_ps(&C[i], c);
    }

    // Scalar processing for remaining elements
    for (; i < 9; i++) {
        C[i] = A[i] + B[i];
    }

    for (int j = 0; j < 9; j++) {
        printf("%f ", C[j]);
    }

    return 0;
}
```

**Execution:**

- First SIMD iteration: processes indices 0–3.
- Second SIMD iteration: processes indices 4–7.
- Scalar operation: processes index 8.

Thus, eight elements are processed using SIMD, and the remaining one element is processed using a normal addition operation.

### General Formula

Let:

- \(N\) = Total number of array elements.
- \(W\) = Number of elements processed by one SIMD register.

Number of SIMD iterations:

\[
\text{SIMD Iterations} = \lfloor N/W \rfloor
\]

Remaining elements:

\[
\text{Remainder} = N \bmod W
\]

For an array of nine floats using `__m128`:

\[
9 / 4 = 2 \text{ complete iterations}
\]

\[
9 \bmod 4 = 1 \text{ remaining element}
\]

## 5. Important Considerations

1. **Memory alignment:** `_mm_loadu_ps()` supports unaligned memory addresses, whereas `_mm_load_ps()` requires 16-byte alignment.

2. **Vector width:** An `__m128` register processes four floats, while wider SIMD registers such as `__m256` and `__m512` can process eight and sixteen floats respectively.

3. **Memory boundaries:** Always ensure that a SIMD load or store accesses valid memory locations.

4. **Tail processing:** When the array size is not divisible by the SIMD width, process the remaining elements separately or use an appropriate masked operation.

5. **Performance:** SIMD reduces the number of instructions needed for data-parallel operations, but actual performance also depends on memory bandwidth, compiler optimizations, and CPU architecture.

## 6. Key Takeaway

SIMD allows a CPU to execute the same operation on multiple data elements simultaneously.

For efficient SIMD programming:

- Load multiple elements into SIMD registers.
- Perform vector operations using SIMD intrinsics.
- Store the results back into memory.
- Use scalar processing or suitable masked operations for remaining elements.

This approach is commonly used in image processing, scientific computing, matrix operations, signal processing, and high-performance applications.
