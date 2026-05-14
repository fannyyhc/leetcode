# 1768. Merge Strings Alternatively

**Link:** https://leetcode.com/problems/merge-strings-alternatively/\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1

**Approach:** Add a char to result alternatively from two strings.\
**Time:** O(m+n) | **Space:** O(m+n)


```python
class Solution(object):
    def mergeAlternately(self, word1, word2):
        """
        :type word1: str
        :type word2: str
        :rtype: str
        """
        n = max(len(word1), len(word2))
        result = ""
        for i in range(n):
            if i < len(word1):
                result += word1[i]
            if i < len(word2):
                result += word2[i]
        return result
```