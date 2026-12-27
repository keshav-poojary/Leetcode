# Assign Cookies

## Idea in simple words

Sort the children's greed requirements and the cookie sizes. Give the smallest cookie that can satisfy the least-greedy child. If a cookie is too small, save the child for a larger cookie and try the next cookie.

This greedy choice avoids using a large cookie on a child who could be satisfied with a smaller one.

## Steps

1. Sort greed values and cookie sizes.
2. Keep one pointer for the current cookie and one for the current child.
3. If the cookie is large enough, assign it and advance both pointers.
4. Otherwise, discard that cookie and try the next one.
5. Return the number of children assigned a cookie.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Cookies
    participant Children
    Caller->>Solution: maxChildren(greed, cookie)
    Solution->>Children: sort greed requirements
    Solution->>Cookies: sort cookie sizes
    loop While cookies and children remain
        Solution->>Cookies: read smallest remaining cookie
        Solution->>Children: read least-greedy remaining child
        alt Cookie is large enough
            Solution->>Solution: count child as satisfied
            Solution->>Cookies: move to next cookie
            Solution->>Children: move to next child
        else Cookie is too small
            Solution->>Cookies: move to next cookie
        end
    end
    Solution-->>Caller: number of satisfied children
```

## Complexity

Let `c` be the number of cookies and `g` the number of children.

- Time: `O(c log c + g log g)` for sorting.
- Extra space: `O(1)` apart from sorting implementation details.

The input arrays are sorted in place, so their order changes.
