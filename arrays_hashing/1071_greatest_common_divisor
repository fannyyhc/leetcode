# 1071. Greatest Common Divisor of the Strings

**Link:** https://leetcode.com/problems/greatest-common-divisor-of-strings/\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1

**Approach:** Define a function to determine if two strings are divisible by a length, if true, find the common divisor by the length.\
**Time:** O(min(m,n)(m+n)) | **Space:** O(min(m,n))


```python
class Solution(object):
    def gcdOfStrings(self, str1, str2):
        """
        :type str1: str
        :type str2: str
        :rtype: str
        """
        len1, len2 = len(str1), len(str2)

        def isDivisable(l):
            if len1 % l or len2 % l:
                return False
            f1, f2 = len1 // l, len2 //l
            return str1[:l] * f1 == str1 and str1[:l] * f2 == str2


        for l in range(min(len1, len2), 0, -1):
            if isDivisable(l):
                return str1[:l]
        return ""
```

---

## Notes

- The remainder should be 0 for both strings when divided by a length.
- Greedy algo: loop starts from the longest possible divisor.