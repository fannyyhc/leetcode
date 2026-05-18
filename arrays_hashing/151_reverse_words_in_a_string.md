# 151. Reverse Words in a String

**Link:** https://leetcode.com/problems/reverse-words-in-a-string/\
**Difficulty:** Medium\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1 (Intuition)

**Approach:** Strip and split the string into words, reverse the list, then join with a single space.\
**Time:** O(n) | **Space:** O(n)


```python
class Solution(object):
    def reverseWords(self, s):
        words = s.strip().split()
        reverse = words[::-1]
        return " ".join(reverse)
```

---

## Notes

- The `split()` call without arguments handles multiple spaces and leading/trailing whitespace automatically
