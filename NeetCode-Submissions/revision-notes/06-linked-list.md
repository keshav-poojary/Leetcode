# Linked List

## Fast and slow pointers

```cpp
ListNode *slow = head, *fast = head;
while (fast && fast->next) {
    slow = slow->next;
    fast = fast->next->next;
}
```

Use for:

- Middle
- Cycle
- Finding cycle start

## Dummy node

Use a dummy before head when the original head may change.

```cpp
ListNode dummy(0, head);
```

Use for removal, merge, reorder, and insertion at the beginning.

## Reverse pointers

```cpp
ListNode *prev = nullptr, *curr = head;
while (curr) {
    ListNode *next = curr->next;
    curr->next = prev;
    prev = curr;
    curr = next;
}
```

## Crucial points

- Save `next` before changing `curr->next`.
- Slow reaches middle differently for odd/even lengths.
- Maintain pointers for previous, current, and next.
- Deep copy a random-pointer list using original-to-copy map or two passes.
- LRU cache combines `unordered_map` and doubly linked list.

**Common bugs:**

- Losing the head or tail.
- Null dereferences after reversal.
- Moving fast pointer before checking `fast->next`.
