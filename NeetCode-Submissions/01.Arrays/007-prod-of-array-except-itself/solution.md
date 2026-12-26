# Product of Array Except Self

## Approach

For each index, the answer is the product of all values to its left multiplied by the product of all values to its right. Build a prefix-product array in a left-to-right pass and a suffix-product array in a right-to-left pass, then multiply corresponding entries.

No division is used, so zero values are handled naturally. This is the approach in `solution.cpp`. It uses two auxiliary arrays; the follow-up can be met by storing prefixes directly in the output and keeping one running suffix product.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Prefix as Left products
    participant Suffix as Right products
    participant Answer
    Caller->>Solution: productExceptSelf(nums)
    loop Left to right, each index i
        Solution->>Prefix: store product before nums[i]
        Solution->>Solution: multiply running product by nums[i]
    end
    loop Right to left, each index i
        Solution->>Suffix: store product after nums[i]
        Solution->>Solution: multiply running product by nums[i]
    end
    Solution->>Suffix: reverse to align indices
    loop Each index i
        Solution->>Answer: append Prefix[i] * Suffix[i]
    end
    Answer-->>Caller: products excluding self
```

## Complexity

- Time: `O(n)`.
- Auxiliary space: `O(n)` for the prefix and suffix arrays, in addition to the output.
