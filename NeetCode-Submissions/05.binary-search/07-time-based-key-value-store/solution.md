# Time-Based Key-Value Store

## Approach

For each key, store its `(value, timestamp)` entries in insertion order. The problem guarantees timestamps for `set` calls are strictly increasing, so each key's vector is already sorted by timestamp.

For `get(key, timestamp)`, binary-search that key's vector for the rightmost entry whose timestamp is less than or equal to the requested timestamp. Return its value, or an empty string if no such entry exists. Return an empty string immediately if the key has never been stored.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant TimeMap
    participant KeyEntries as Entries for key
    Caller->>TimeMap: set(key, value, timestamp)
    TimeMap->>KeyEntries: append (value, timestamp)
    KeyEntries-->>TimeMap: stored
    TimeMap-->>Caller: done
    Caller->>TimeMap: get(key, requested timestamp)
    alt Key is absent
        TimeMap-->>Caller: empty string
    else Key exists
        TimeMap->>KeyEntries: binary-search rightmost timestamp <= requested time
        KeyEntries-->>TimeMap: matching value or no match
        TimeMap-->>Caller: value or empty string
    end
```

## Complexity

Let `q` be the number of distinct keys and `v` the number of values stored for the requested key.

- `set`: `O(log q)` to access the `std::map` key, plus amortized `O(1)` to append.
- `get`: `O(log q + log v)` for map lookup and binary search.
- Space: `O(calls to set)` for stored entries.
