# Sliding Window

## Fixed-size window

Slide one element:

```cpp
int window = 0;
for (int i = 0; i < n; i++) {
    window += nums[i];
    if (i >= k) window -= nums[i - k];
}
```

## Variable-size window

```cpp
int left = 0;
for (int right = 0; right < n; right++) {
    // add nums[right]
    while (/* window is invalid */) {
        // remove nums[left]
        left++;
    }
    // update answer
}
```

## Recognition

- Longest substring with no more than K/X characters.
- Minimum window containing required values.
- Longest repeating substring with at most K replacements.
- Maximum in every window.

## Critical distinctions

- Longest window: expand right, shrink while invalid.
- Minimum window: shrink while valid.
- Fixed window: remove the element leaving the window.
- Character counts must support duplicate and out-of-window values.

**Common bugs:**

- Updating the answer before completing the invalid shrink.
- Forgetting to update the frequency of the removed character.
- Sliding `left` after `right == n` incorrectly.
