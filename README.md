# Solana Shortvec Codec

Encode and decode Solana shortvec compact-u16 lengths.

Encodes and decodes Solana shortvec (compact-u16) values 0-65535 in at most 3 bytes, 7 bits per byte little-endian with continuation bits. Decoding rejects overflow beyond 65535, truncated continuations, trailing bytes, and non-canonical encodings.

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 solana_shortvec.py --encode 65535
{
  "value": 65535,
  "hex": "ffff03",
  "bytes": 3
}
```

## Limits

Codec for the length prefix only; it does not parse full Solana transactions or contact RPC.

## Get it

- **Payhip:** https://payhip.com/b/Tx32p ($7)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
