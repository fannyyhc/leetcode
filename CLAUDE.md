# LeetCode Repo — Claude Code Instructions

## About This Repo
Personal LeetCode solution repository organized by topic, used for software engineering interview prep.
Solutions are written in Python and stored as `.md` files so multiple approaches and notes can live in one place.

---

## Creating a New Solution File

When asked to create a new solution file, follow these steps:

1. **Name the file** using the format `{number}_{snake_case_title}.md`
   - Example: `217_contains_duplicate.md`
2. **Place it** in the correct topic folder (see folder list below)
3. **Use the template below** exactly — do not add or remove sections
4. **The user will provide the solution code.** From it, infer:
   - `{Approach Name}` — a short label for the technique used
   - `{one sentence description}` — one sentence describing the approach
   - `**Time:** O() | **Space:** O()` — Big O complexity

### Template

```
# {number}. {Title}

**Link:** {url}\
**Difficulty:** {Easy/Medium/Hard}\
**Topic:** {Topic}\
**Status:** ⚠️ Revisit

---

## Solution 1 {Approach Name}

**Approach:** {one sentence description}\
**Time:** O() | **Space:** O()


```python
{code}
```

---

## Notes

-
```

### Approach Name Conventions

- `(Intuition)` — first attempt, how the problem was solved instinctively
- `✅` — best/optimal solution (e.g., `## Solution 2 ✅`)

---

## Topic Folders

| Folder | Topic |
|--------|-------|
| `arrays_hashing` | Arrays & Hashing |
| `two_pointers` | Two Pointers |
| `sliding_window` | Sliding Window |
| `stack` | Stack |
| `binary_search` | Binary Search |
| `linked_list` | Linked List |
| `trees` | Trees |
| `tries` | Tries |
| `heap_priority_queue` | Heap / Priority Queue |
| `backtracking` | Backtracking |
| `graphs` | Graphs |
| `advanced_graphs` | Advanced Graphs |
| `dp_1d` | 1D Dynamic Programming |
| `dp_2d` | 2D Dynamic Programming |
| `greedy` | Greedy |
| `intervals` | Intervals |
| `math_geometry` | Math & Geometry |
| `bit_manipulation` | Bit Manipulation |

---

## Adding a Second Solution

When asked to add another solution to an existing file, append the following after the last solution:

```
## Solution {n} {Approach Name}

**Approach:** {one sentence description}\
**Time:** O() | **Space:** O()


```python
{code}
```
```

---

## Updating Status

When a problem is marked as solved, change the status field from:
`**Status:** ⚠️ Revisit`
to:
`**Status:** ✅ Solved`

---

## Commit Messages

Use these prefixes when committing:

| Prefix | When to use |
|--------|-------------|
| `solve:` | Adding a new solution |
| `fix:` | Correcting a wrong solution |
| `refactor:` | Improving an existing solution |
| `docs:` | Updating README or comments |
| `init:` | First-time setup |
