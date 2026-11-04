# erasure plan

Erasure coding for Mettle. Users: FreeDRS (chunk storage across nodes), MeoDB (replication, later).

## What we take from the references

- Intel ISA-L: split-table GF multiply with byte shuffles (PSHUFB style), the
  "encode many outputs per pass over the input" loop, Cauchy matrix option.
- klauspost/reedsolomon: simple API (Encode, Verify, Reconstruct, ReconstructData,
  Split, Join), streaming over readers, inversion-matrix cache, GF(2^16) "leopard" mode
  for more than 256 shards.
- Backblaze JavaReedSolomon: clear, small reference code; the systematic Vandermonde
  matrix used as the test oracle.
- Jerasure: Cauchy and bit-matrix codes, the published test vectors and code families.

Default matrix: systematic Vandermonde (same output as klauspost and Backblaze, so their
vectors work as tests). Cauchy is an option.

## Module layout

```
src/erasure.mettle          facade, re-exports everything
src/core/status.mettle      ERASURE_OK, ERASURE_E_* error codes
src/core/shards.mettle      shard set type, size checks, split and join helpers
src/gf8/tables.mettle       GF(2^8) log, exp, mul and inverse tables (poly 0x11D)
src/gf8/mul.mettle          scalar mul, mul-add over byte slices
src/gf8/simd.mettle         split-table (low/high nibble) shuffle kernels
src/gf8/matrix.mettle       matrix build (Vandermonde, Cauchy), invert, sub-matrix
src/gf16/field.mettle       GF(2^16) tables and mul
src/gf16/leopard.mettle     FFT-based codec for wide stripes (up to 65536 shards)
src/rs/codec.mettle         Reed-Solomon codec: new, encode, verify, reconstruct
src/rs/cache.mettle         cache of inverted matrices keyed by the lost-shard set
src/rs/stream.mettle        streaming encode and reconstruct over large chunks
src/xor/parity.mettle       single XOR parity: encode, verify, rebuild one lost shard
tests/                      unit, vector, round-trip and fuzz tests
bench/                      encode and reconstruct throughput
examples/                   encode a file into shards, rebuild after losing some
docs/api.md                 API reference
```

## Build order

1. core: status codes and shard set type.
2. gf8 tables and scalar mul, checked against the published tables.
3. gf8 matrix: Vandermonde and Cauchy build, inversion. Tests against Backblaze output.
4. rs codec with the scalar path: encode, verify, reconstruct (data only and all).
   Round-trip tests for many (k, m) pairs and every loss pattern for small sets.
5. xor parity mode.
6. gf8 simd kernels; check they match the scalar path byte for byte; bench.
7. Inversion-matrix cache.
8. Streaming encode and reconstruct.
9. gf16 field and the wide-stripe codec.
10. Fuzz every entry point (bad sizes, bad counts, too many losses must return errors,
    never crash). Tests pass in debug and release.
11. Bench, examples, docs/api.md, README, LICENSE. Push to Lex-Dellimere/Erasure.

## Notes

- SIMD speed depends on what Mettle can emit. If byte shuffles are missing, use a
  64-bit word path and report the gap to Overlord.
