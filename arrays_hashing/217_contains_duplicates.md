# 217. Contains Duplicate

**Link:** https://neetcode.io/problems/duplicate-integer/question\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1 (Intuition)

**Approach:** Use a list to track visited items.\
**Time:** O(n²) | **Space:** O(n)

```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        visit = []
        for num in nums:
            if num in visit:
                return True
            else:
                visit.append(num)
        return False
```

## Solution 2 ✅

**Approach:** Use a set to track visited items.\
**Time:** O(n) | **Space:** O(n)

```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        visit = set()
        for num in nums:
            if num in seen:
                return True
            visit.add(num)
        return False
```

## Solution 3

**Approach:** Sort nums to check if equals to [i+1]\
**Time:** O(nlogn) | **Space:** O(n)

```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        nums.sort()
        for i in range(len(nums)-1):
            if nums[i] == nums[i+1]:
                return True
        return False
```
