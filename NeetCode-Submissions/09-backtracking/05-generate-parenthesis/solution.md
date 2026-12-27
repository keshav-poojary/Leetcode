# Generate Parentheses

## Idea in simple words

Build the string one bracket at a time. Never add more closing brackets than opening brackets already used; that keeps every prefix valid. Add an opening bracket while any remain, and add a closing bracket only when it can match an opening bracket.

The code tracks how many opening and closing brackets are still available.

## Steps

1. Start with `n` opening and `n` closing brackets left.
2. Add `(` when opening brackets remain.
3. Add `)` only when there are fewer closing brackets left than opening brackets left; that means an opening bracket is available to match.
4. Save the string when no brackets remain.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Search as Recursive search
    participant Answer
    Caller->>Search: generateParenthesis(n)
    alt No opening or closing brackets remain
        Search->>Answer: save completed string
    else Opening brackets remain
        Search->>Search: add '(' and recurse
    end
    opt A closing bracket can match an earlier opening bracket
        Search->>Search: add ')' and recurse
    end
    Search-->>Caller: all valid strings
```

## Complexity

There are `Catalan(n)` valid strings, and each has length `2n`.

- Time: `O(Catalan(n) * n)` including copying completed strings.
- Space: `O(n)` for the current string and recursion, not counting the returned strings.
