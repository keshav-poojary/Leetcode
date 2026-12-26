# Plus One

## Idea in simple words

Start at the last digit, because it is the ones place. If it is less than 9, add one and finish. If it is 9, change it to 0 and carry the one to the digit before it. If every digit was 9, add a new leading `1`.

## Steps

1. Move from the last digit toward the front.
2. If the current digit is less than 9, increment it and return.
3. Otherwise, change it to 0 and continue carrying.
4. If the loop finishes, insert `1` at the front.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Digits
    Caller->>Solution: plusOne(digits)
    loop From last digit toward first
        Solution->>Digits: read current digit
        alt Digit is less than 9
            Solution->>Digits: increment digit
            Solution-->>Caller: updated digits
        else Digit equals 9
            Solution->>Digits: change digit to 0
            Solution->>Solution: carry one to the previous digit
        end
    end
    Solution->>Digits: insert leading 1
    Solution-->>Caller: updated digits
```

## Complexity

- Time: `O(n)` in the worst case.
- Extra space: `O(1)` aside from possible storage growth when inserting a leading digit.
