# Stack

## Core pattern

Last-in, first-out is useful when the most recent unmatched value determines the answer.

```cpp
stack<int> st;
for (int x : nums) {
    while (!st.empty() && /* x resolves st.top() */) {
        st.pop();
    }
    st.push(x);
}
```

## Monotonic stack

- Next greater: maintain decreasing stack.
- Next smaller: maintain increasing stack.
- Daily temperatures: store indices, pop resolved elements.
- Histogram: use increasing heights and boundary sentinels.

## Other stack patterns

- Valid parentheses: push open delimiters.
- Min stack: store value and minimum together or use two stacks.
- Reverse Polish notation: operators pop two operands.
- Monotonic stack + greedy: Car Fleet.

## Crucial points

- For next greater, pop when the new value is greater.
- For next smaller, pop when the new value is smaller.
- Store indices when distance or width is required.
- Histogram: width is `i - leftBoundary - 1`.

**Common bugs:**

- Testing the wrong stack order.
- Forgetting the final pop phase.
- Popping operands in the wrong order for division/subtraction.
