# Arrays and Hashing

## Patterns

### Frequency map

Use a map/set for duplicate detection, anagrams, top-K frequency, or missing values.

```cpp
unordered_map<int, int> count;
for (int x : nums) count[x]++;
```

**Crucial point:** map lookup is `O(1)` average; map iteration is not required to preserve input order.

### Seen-past-values lookup

Store values before or after as needed.

```cpp
unordered_map<int, int> seen;
for (int i = 0; i < n; i++) {
    // complement = target - nums[i]
}
```

**Crucial point:** insert/check order determines whether the current pair is valid.

### Prefix or encoded state

Use when the answer depends on a repeated aggregate, prefix, or structure.

**Problems to recognize:**

- Contains duplicate
- Valid anagram
- Two sum
- Group anagrams
- Top K frequent elements
- Encode/decode strings
- Product except self
- Valid sudoku
- Longest consecutive sequence

**Common bugs:**

- Counting an element twice for a pair.
- Using sorting when the constraints require `O(n)`.
- Ignoring duplicate groups.
- Forgetting that a product-except-self result cannot use division.
