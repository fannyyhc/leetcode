# 238. Product of Array Except Self

**Link:** https://leetcode.com/problems/product-of-array-except-self/\
**Difficulty:** Medium\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1

**Approach:** Prefix and postfix. First loop yields product of all element left. Second loop yields product of all element right.
The result array perform multiplication in the second loop without creating a new array.\
**Time:** O(n) | **Space:** O(n)


```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        pre = 1
        res = [1] * len(nums)
        for i in range(len(nums)):
            res[i] = pre
            pre *= nums[i]
        post = 1
        for i in range(len(nums)-1, -1, -1):
            res[i] *= post
            post *= nums[i]
        return res
```

---

## Notes

- Assume prefix and postfix to be 1. (num * 1 = num itself)