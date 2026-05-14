# 1431. Kids With the Greatest Number of Candies

**Link:** https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1

**Approach:** Use a list to store true/false where kids has >= max(candies) after receiving extra.\
**Time:** O(n) | **Space:** O(n)


```python
class Solution(object):
    def kidsWithCandies(self, candies, extraCandies):
        """
        :type candies: List[int]
        :type extraCandies: int
        :rtype: List[bool]
        """
        maxCandies = max(candies)
        result = []
        for candy in candies:
            if candy + extraCandies >= maxCandies:
                result.append(True)
            else:
                result.append(False)
        return result
```