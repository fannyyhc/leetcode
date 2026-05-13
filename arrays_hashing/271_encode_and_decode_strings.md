# 271. Encode and Decode Strings

**Link:** https://neetcode.io/problems/string-encode-and-decode/question\
**Difficulty:** Medium\
**Topic:** Arrays & Hashing\
**Status:** ⚠️ Revisit

---

## Solution 1

**Approach:** Use ":;" as delimiter.\
**Time:** O(m) | **Space:** O(m+n)

```python
class Solution:

    def encode(self, strs: List[str]) -> str:
        if len(strs) == 0:
            return ""
        res = ""
        for s in strs:
            res = res + s + ":;"
        return res

    def decode(self, s: str) -> List[str]:
        return s.split(":;")[:-1]

```

---

## Solution 2 ✅

**Approach:** Use the length of string and a `#` as delimeter.\
**Time:** O(m) | **Space:** O(m+n)

```python
class Solution:
    def encode(self, strs: List[str]) -> str:
        res = ""
        for s in strs:
            res += str(len(s)) + "#" + s  # e.g. "5#hello"
        return res

    def decode(self, s: str) -> List[str]:
        res = []
        i = 0

        while i < len(s):
            j = i
            while s[j] != '#':
                j += 1
            length = int(s[i:j])
            i = j + 1
            j = i + length
            res.append(s[i:j])
            i = j

        return res
```

---

## Notes

- Delimeter design is what's important here.
