# 242. Valid Anagram

**Link:** https://neetcode.io/problems/is-anagram/question\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved

---

## Solution 1 (Intuition)

**Approach:** Convert str to list. Compare each char by removing found char.\
**Time:** O(n²) | **Space:** O(n)


```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        s = list(s)
        t = list(t)
        for c in t:
            if c in s:
                s.remove(c)
            else:
                return False
        return True
```

## Solution 2 ✅

**Approach:** Use a hashmap (dict) to track char count.\
**Time:** O(n) | **Space:** O(1) since fixed set of 26 chars


```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        countS, countT = {}, {}

        for i in range(len(s)):
            countS[s[i]] = 1 + countS.get(s[i], 0)
            countT[t[i]] = 1 + countT.get(t[i], 0)

        return countS == countT
```

## Solution 3

**Approach:** Compare two sorted str.\
**Time:** O(nlogn) | **Space:** O(n)


```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        return sorted(s) == sorted(t)
```

---

## Notes

- The hash map approach has space O(1) because the fixed alphabet set.
