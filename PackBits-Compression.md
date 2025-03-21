LPrint provides a pair of functions that implement the classic PackBits compression algorithm as defined in many places, including at <https://en.wikipedia.org/wiki/PackBits>.

Sources:

- "lprint-common.c": PackBits code
- "lprint.h": API definitions


API
===

The PackBits API consists of two functions:

- [`lprintPackBitsAlloc`](#lprintpackbitsalloc): Allocate an output buffer large enough for a given input.
- [`lprintPackBitsCompress`](#lprintpackbitscompress): Compress an input buffer.


lprintPackBitsAlloc
-------------------

```c
unsigned char *       // O - Pointer to compression buffer
lprintPackBitsAlloc(
    size_t len)       // I - Size of input buffer
```

Allocate a PackBits compression buffer. Free the returned pointer with `free()`...


lprintPackBitsCompress
----------------------

```c
size_t                         // O - Number of compressed bytes
lprintPackBitsCompress(
    unsigned char       *dst,  // I - Destination buffer
    const unsigned char *src,  // I - Source buffer
    size_t              len)   // I - Number of source bytes (at least 3)
```

PackBits compress some bytes to the destination buffer.

The destination should be allocated wth `lprintPackBitsAlloc()`.

