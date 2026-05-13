# 1. Two Sum

**Link:** https://leetcode.com/problems/two-sum/\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1 (Intuition)

**Approach:** Check every pair of numbers until the target sum is found.\
**Time:** O(n²) | **Space:** O(1)

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        for i in range(len(nums)):
            for j in range(len(nums)):
                if nums[i] + nums[j] == target and i != j:
                    return [i, j]

```

## Solution 2 ✅

**Approach:** Store each number's index as we iterate. For each element, check if its difference already exists in the map.\
**Time:** O(n) | **Space:** O(n)

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        numMap = {}

        for i, n in enumerate(nums):
            difference = target - n
            if difference in numMap:
                return [numMap[difference], i]
            numMap[n] = i
        return
```

---

## Notes

- The hash map approach trades space for time.
