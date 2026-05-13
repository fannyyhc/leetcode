# 049. Group Anagrams

**Link:** https://neetcode.io/problems/anagram-groups/question\
**Difficulty:** Medium\
**Topic:** Arrays & Hashing\
**Status:** ⚠️ Revisit

---

## Solution 1 ✅

**Approach:** Count each char of a word and convert to a tuple to store as key in dict. Group anagrams as value.\
**Time:** O(nm) | **Space:** O(nm)

```python
class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        strsMap = {}

        def countChar(word):
            chars = [0] * 26
            for c in word:
                chars[ord(c)-97] += 1
            return tuple(chars)

        for word in strs:
            count = countChar(word)
            strsMap[count] = [word] + strsMap.get(count, [])

        return list(strsMap.values())

```

---

## Notes

- The key must be hashable (kind of like immutable), so tuple it is.