# Encode and Decode Strings

## Approach

Use a length-prefixed representation for each string: write its character count, a delimiter such as `/:`, then exactly that many string characters. Concatenate these records. To decode, parse the decimal length up to the delimiter, then consume exactly that many characters before parsing the next record.

Length-prefixing makes the boundary unambiguous even if the original string contains the delimiter or other ASCII characters. The delimiter must be recognized as part of the framing format; it is not used to search for the end of the string.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Encoder
    participant Buffer as Encoded string
    participant Decoder
    participant Output as Decoded strings
    Caller->>Encoder: encode(["Hi", "a/:b"])
    loop For each input string
        Encoder->>Encoder: calculate string length
        Encoder->>Buffer: append length + "/:" + string
    end
    Buffer-->>Caller: encoded records
    Caller->>Decoder: decode(encoded records)
    loop Until input is consumed
        Decoder->>Buffer: parse length up to "/:"
        Buffer-->>Decoder: length L
        Decoder->>Buffer: consume next L characters
        Buffer-->>Decoder: original string
        Decoder->>Output: append original string
    end
    Output-->>Caller: decoded strings
```

## Complexity

Let `N` be the total number of characters across all input strings.

- Time: `O(N)` for encoding and decoding.
- Space: `O(N)` for the encoded representation and decoded output.

## Current implementation caveat

The current `solution.cpp` joins strings with `@` and splits on that character. It loses empty strings and cannot correctly round-trip strings containing `@`, so it does not satisfy the problem's arbitrary-character requirement. Use the length-prefixed framing above to make the encoding unambiguous.
