# Coding Practice

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. How should you answer a coding interview problem?

Restate the contract, ask about constraints and duplicates, describe a solution, analyze complexity, implement clearly, and test edge cases.

## 2. How do you detect a cycle in a linked list?

Use Floyd's slow and fast pointers. The fast pointer advances two nodes while the slow pointer advances one.

```java
boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

## 3. How do you find the longest common prefix?

Compare a prefix against each string while it is not a prefix, shrinking until a match remains. Complexity is proportional to scanned characters.

## 4. How does a sliding window solve array problems?

It maintains a moving range and updates aggregate state incrementally, avoiding repeated full-range scans.

**Example — shortest non-empty subarray with sum exactly `target`:** For arbitrary integers, keep the earliest index for each prefix sum. At each end index, look for `prefixSum - target`; the difference in indices is a matching subarray length. This gives expected $O(n)$ time and $O(n)$ extra space with a hash map. A two-pointer sliding window is simpler for non-negative values and positive targets, but is not generally correct when negative values can appear.

```java
int shortestExactSum(int[] values, long target) {
    Map<Long, Integer> earliestIndex = new HashMap<>();
    earliestIndex.put(0L, -1);

    long prefixSum = 0;
    int shortest = Integer.MAX_VALUE;
    for (int end = 0; end < values.length; end++) {
        prefixSum += values[end];
        Integer prior = earliestIndex.get(prefixSum - target);
        if (prior != null) {
            shortest = Math.min(shortest, end - prior);
        }
        earliestIndex.putIfAbsent(prefixSum, end);
    }
    return shortest == Integer.MAX_VALUE ? 0 : shortest;
}
```

## 5. How do you find top K elements efficiently?

Use a bounded heap of size K, or a bucket/radix strategy when the value range makes it suitable.

## 6. How do you implement LRU cache behavior?

Combine a hash map for O(1) lookup with a doubly linked list for O(1) recency updates.

## 7. How do you reverse a string safely?

Use `StringBuilder.reverse()` for simple Java strings, but understand that Unicode surrogate pairs and grapheme clusters may need more advanced text handling.

## 8. What edge cases should you test in an interview solution?

Empty input, one item, duplicates, negative numbers, overflow, sorted and unsorted data, null values, large input, and exact boundary values.

**Follow-up:** Which data structure would you choose for K most frequent integers and why?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
