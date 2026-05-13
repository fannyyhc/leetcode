# 347. Top K Frequent Elements

**Link:** https://neetcode.io/problems/top-k-elements-in-list/question\
**Difficulty:** Medium\
**Topic:** Arrays & Hashing\
**Status:** ⚠️ Revisit

---

## Solution 1

**Approach:** Use a dict to store num and its frequency. Sort the dict by value in descending order to get k elements.\
**Time:** O(nlogn) | **Space:** O(n)

```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        count = {}
        for num in nums:
            if num in count:
                count[num] += 1
            else:
                count[num] = 1

        sorted_count = dict(sorted(count.items(), key=lambda item:item[1], reverse=True))
        return list(sorted_count.keys())[:k]
```

---

## Solution 2 (bucket sort) ✅

**Approach:** Use a dict to store count then save the num to a list based on their frequencies (as index).\
**Time:** O(n) | **Space:** O(n)

```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        count = {}
        freq = [[] for i in range(len(nums) + 1)]

        for num in nums:
            if num in count:
                count[num] += 1
            else:
                count[num] = 1

        for key, value in count.items():
            freq[value].append(key)

        res = []
        for i in range(len(freq) - 1, 0, -1):
            for n in freq[i]:
                res.append(n)
                if len(res) == k:
                    return res
```

---

## Notes

- Lambda is a shorthand function. `item[1]` is the value.
- Frequency can never exceed n, so using it as index of bucket sort can keep time O(n).
