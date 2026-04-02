# SIMD Base64 Optimization TODO

## Current Implementation

The current hot paths for Base64 encoding and decoding in this repository are implemented using word-sized bitwise operations and sequential memory accesses. Specifically, the implementation resides in `src/Data/ByteString/Base64/Internal/W16/Loop.hs` and `src/Data/ByteString/Base64/Internal/W64/Loop.hs`.

For encoding, the algorithm packs 3 bytes (24 bits) into the first 6 bits of 4 `Word12` elements, utilizing encoding table lookups. The `Word64` optimized path (`W64.Loop.hs`) reads 8 bytes (as a `Word64`), extracts the 24-bit chunks using bitwise shifts and masks, performs lookup table (`etable`) queries for the corresponding Base64 characters, and recombines the results using bitwise ORs to write 8 encoded bytes at once.

For decoding, it reads 4 Base64 characters, looks up their 6-bit values in a decoding table (`dtable`), and packs them into a 24-bit word using bitwise shifts and ORs. It then extracts the original 3 bytes.

While this approach is fast for scalar operations, it does not fully exploit data-parallelism that modern SIMD (Single Instruction, Multiple Data) architectures offer. State-of-the-art Base64 implementations (like those by Wojciech Muła using AVX2 or SSSE3) can process 16, 32, or even 64 bytes at a time by avoiding memory-based lookup tables and instead using parallel vector table lookups (`pshufb` on x86, `tbl` on ARM) along with parallel vector bitwise logical operations and shifts.


## Required SIMD Operations for High-Performance Base64

To achieve a true SIMD implementation of Base64 encoding/decoding, the following vector operations are fundamentally required:

1. **Vector Loads/Stores**: To load and store 16, 32, or 64 bytes at once (e.g., `_mm_loadu_si128`, `_mm256_loadu_si256`).
2. **Vector Bitwise Logic**: Fast, parallel bitwise AND, OR, and XOR across entire vectors. This is essential for isolating 6-bit chunks and merging bytes.
3. **Vector Bitwise Shifts**: Parallel logical shifts (e.g., `_mm_srli_epi32`, `_mm_slli_epi32`) to move bits into their correct positions for unpacking/packing the 24-bit/32-bit vector lanes.
4. **Vector Byte Shuffles / Dynamic Lookups**: A dynamic byte shuffle instruction, such as `pshufb` (`_mm_shuffle_epi8`) on x86 or `vqtbl1q_u8` on ARM. This instruction is critical for taking 4-bit nibbles and simultaneously mapping them to their corresponding ASCII Base64 characters in parallel, entirely replacing the need for scalar memory `dtable`/`etable` lookups.
5. **Vector Comparisons & Blending**: To handle edge cases, detect invalid characters (by checking ranges), or mask out particular bytes.


## Current Status in GHC 9.14 (GHC.Exts / GHC.Internal.Exts)

GHC 9.14 introduces several SIMD vector types and operations natively via `GHC.Exts` (underlying implementations in `GHC.Internal.Exts`).

**What is currently available:**
* **Vector Types:** `Word8X16#`, `Word16X16#`, `Word32X16#`, `Word8X32#`, `Word8X64#`, and corresponding `Int` vectors are available.
* **Memory Access:** Operations to read/write vectors to/from unboxed arrays and addresses are available (e.g., `readWord8X16OffAddr#`, `writeWord8X16OffAddr#`).
* **Basic Arithmetic:** Vector arithmetic like `plusWord8X16#`, `minusWord8X16#`, `timesWord8X16#`, `quotWord8X16#`, and `remWord8X16#` are provided.
* **Static Vector Shuffles:** Operations like `shuffleWord8X16#` exist. (Note: These typically map to static shuffle operations where the permutation indices must be known at compile time, which differs from dynamic byte-level lookup tables like `pshufb`).
* **Broadcast/Insert:** Functions to create vectors from scalars (`broadcastWord8X16#`) and unpack them.


## Missing PrimOps (Wishlist for GHC)

While GHC 9.14 has laid strong foundations for SIMD, a high-performance vectorization of Base64 encoding/decoding is currently blocked by missing logical and bitwise primitives.

Here is the checklist of required SIMD PrimOps that need to be added to GHC to support this:

- [ ] **Vector Bitwise Logical Operations**
  - `andWord8X16#` / `andWord16X16#` / `andWord32X16#` / etc.
  - `orWord8X16#` / `orWord16X16#` / `orWord32X16#` / etc.
  - `xorWord8X16#` / `xorWord16X16#` / `xorWord32X16#` / etc.
  - `notWord8X16#` / `notWord16X16#` / `notWord32X16#` / etc.
  - *Context:* Necessary for masking bits and recombining chunks of Base64 data (e.g., isolating 6-bit Base64 indices from an 8-bit byte stream).

- [ ] **Vector Bitwise Shifts**
  - `shiftLWord16X16#` / `shiftRLWord16X16#` / `shiftRAInt16X16#` / etc.
  - *Context:* Required to shift bits across boundaries (e.g., shifting the 6-bit Base64 indices into their final positions within the byte boundaries). Standard Base64 SIMD algorithms heavily rely on 16-bit or 32-bit vector shifts.

- [ ] **Dynamic Vector Byte Shuffle / Table Lookup**
  - e.g., `pshufbWord8X16#` or a dynamic `shuffleWord8X16#` that accepts a vector of indices, not just a compile-time static mask.
  - *Context:* This is the most critical operation for SIMD Base64. It maps to `_mm_shuffle_epi8` (`pshufb`) on x86 or `vqtbl1q_u8` on ARM. It allows for in-register table lookups to instantly translate 4-bit nibbles into corresponding Base64 ASCII codes in parallel without hitting memory.

- [ ] **Vector Comparisons / Masks**
  - `eqWord8X16#`, `gtWord8X16#`, `ltWord8X16#` (returning a mask vector).
  - *Context:* Needed for fast validation, to check if decoded characters fall within valid ASCII ranges simultaneously.
