# Letter Combinations of a Phone Number

## Idea in simple words

Each digit maps to a few letters. For every digit, choose one of its letters and add it to the current string. When a letter has been chosen for every digit, save the completed combination.

## Steps

1. Create the digit-to-letters mapping.
2. Look up the letters for the current digit.
3. Try each letter, add it to the current combination, and recurse to the next digit.
4. Remove the letter when returning so another choice can be tried.
5. Save the combination after processing all digits.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Search as Recursive search
    participant Mapping as Digit-letter map
    participant Answer
    Caller->>Search: letterCombinations(digits)
    Search->>Mapping: look up letters for current digit
    Mapping-->>Search: possible letters
    loop For each possible letter
        Search->>Search: append letter
        alt All digits have a letter
            Search->>Answer: save combination
        else More digits remain
            Search->>Search: recurse for next digit
        end
        Search->>Search: remove letter before next choice
    end
    Search-->>Caller: all letter combinations
```

## Complexity

Let `d` be the number of digits and `C` the number of combinations.

- Time: `O(C * d)` to build and return the strings.
- Extra space: `O(d)` for recursion and the current combination, not counting the returned combinations.
- At most `4^d` combinations are produced.
