# erasure

Erasure coding for Mettle, written in pure Mettle.

- Reed-Solomon over GF(2^8), and GF(2^16) for wide stripes
- Any k data shards plus m parity shards; rebuild from any k shards
- Streaming encode and rebuild over large chunks
- Fast GF multiply with split tables and SIMD byte shuffles
- Simple XOR parity mode

Status: early. Nothing usable yet. See PLAN.md.

## License

Apache-2.0
