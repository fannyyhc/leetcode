# 605. Can Place Flowers

**Link:** https://leetcode.com/problems/can-place-flowers/\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1

**Approach:** Pad both ends with 0, then greedily plant whenever three consecutive empty spots are found, updating the array in place to block neighbors.\
**Time:** O(n) | **Space:** O(n)


```python
class Solution(object):
    def canPlaceFlowers(self, flowerbed, n):
        """
        :type flowerbed: List[int]
        :type n: int
        :rtype: bool
        """
        flowerbed = [0] + flowerbed + [0]
        count = 0
        for i in range(1, len(flowerbed) - 1):
            if (flowerbed[i] == 0 and flowerbed[i-1] == 0 and flowerbed[i+1] == 0):
                flowerbed[i] = 1
                count += 1
        return count >= n
```

---

## Notes

- Recognize the edge cases that need front and end padding 0 to solve.