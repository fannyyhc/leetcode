# 🧩 LeetCode Solutions

![Language](https://img.shields.io/badge/Language-Python-3776AB?style=flat&logo=python&logoColor=white)
![Problems Solved](https://img.shields.io/badge/Problems%20Solved-12-orange?style=flat)
![Goal](https://img.shields.io/badge/Goal-Interview%20Prep-blueviolet?style=flat)
![Last Updated](https://img.shields.io/badge/Last%20Updated-May%202026-lightgrey?style=flat)

Personal repository of LeetCode solutions written in Python, organized by topic. Built as an ongoing resource for software engineering interview preparation — covering problems across multiple curated lists and problem sets.

---


## 📊 Progress Tracker

| Topic | Solved |
|-------|--------|
| Arrays & Hashing | 12 |
| Two Pointers | 0 |
| Sliding Window | 0 |
| Stack | 0 |
| Binary Search | 0 |
| Linked List | 0 |
| Trees | 0 |
| Tries | 0 |
| Heap / Priority Queue | 0 |
| Backtracking | 0 |
| Graphs | 0 |
| Advanced Graphs | 0 |
| 1D Dynamic Programming | 0 |
| 2D Dynamic Programming | 0 |
| Greedy | 0 |
| Intervals | 0 |
| Math & Geometry | 0 |
| Bit Manipulation | 0 |
| **Total** | **12** |

---

## 🗂️ Solution Format

Each problem is stored as a .md file named {problem_number}_{snake_case_title}.md.

## 1. Two Sum

**Link:** https://leetcode.com/problems/two-sum/\
**Difficulty:** Easy\
**Topic:** Arrays & Hashing\
**Status:** ✅ Solved  |  ⚠️ Revisit

---

## Solution 1 — Brute Force

**Approach:** Check every pair of numbers until the target sum is found.\
**Time:** O(n²) | **Space:** O(1)

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):
                if nums[i] + nums[j] == target:
                    return [i, j]
```

---

## Solution 2 — Hash Map

**Approach:** Store each number's index as we iterate. For each element, check if its complement already exists in the map.\
**Time:** O(n) | **Space:** O(n)

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        seen = {}
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
```

---

## Notes

- The hash map approach trades space for time — worth knowing both for interviews

---

## 🚀 Running Solutions Locally

**Requirements:** Python 3.10+

```bash
# Clone the repo
git clone https://github.com/<your-username>/leetcode.git
cd leetcode
```

Solutions are written in Python inside `.md` files. To run a solution, copy the code block into a `.py` file or paste it directly into your editor / LeetCode.

No external libraries are required — solutions use only the Python standard library.

---

## 🧠 Approach & Resources

Problems are organized by topic and pattern rather than by problem set, so solutions from NeetCode 150, Blind 75, LeetCode 75, or any other list all live in the same structure.

**Key Resources:**
- [NeetCode.io](https://neetcode.io/practice) — roadmap, video walkthroughs
- [LeetCode](https://leetcode.com) — problem set
- [Python Docs](https://docs.python.org/3/) — standard library reference

---

## 📌 Goals

- [ ] Build a strong foundation across all core topics
- [ ] Write clear time/space complexity notes for every solution
- [ ] Continuously revisit and improve past solutions

---

*Updated regularly as problems are completed.*
