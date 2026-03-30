---

## Task 2: If a well-balanced binary search tree contains 1,000 values, what is the maximum number of steps it would take to search for a value?

In a well-balanced binary search tree, searching is very fast because each step cuts down the number of possible values by about half.

The time complexity for searching in a balanced BST is:

`O(log n)`

So for 1,000 values:

`log2(1000) ≈ 9.97`

So the maximum number of steps would be about **10 steps**.

### Answer:
A well-balanced binary search tree with 1,000 values would take about **10 steps** at most to search for a value.

### Explanation:
This is much better than checking values one by one. In a regular list, it could take up to 1,000 checks in the worst case, but in a balanced BST it only takes around 10.

---

## Task 3: Write an algorithm that finds the greatest value within a binary search tree

In a binary search tree, the greatest value is always found by going all the way to the right.

That is because every value on the right side is greater than the current node.

### Algorithm

```text
findGreatest(root)
    current = root

    while current.right is not null
        current = current.right

    return current.data
