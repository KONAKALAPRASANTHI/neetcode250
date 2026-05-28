# 🧩 First Missing Positive

## 📖 Problem Statement

Given an unsorted integer array `nums`, return the smallest missing positive integer.

You must implement an algorithm that runs in:

* **O(n)** time
* **O(1)** auxiliary space

---

## 🔍 Example

**Input:**

```id="m8x2qp"
nums = [-2,-1,0]
```

**Output:**

```id="z4v9ld"
1
```

---

## 💡 Description

We use the array itself to place numbers in their correct positions.

### Key Observation

For an array of length `n`:

* The correct position for number `x` is `x - 1`
* Example:

  * `1` should be at index `0`
  * `2` should be at index `1`

### Approach

1. Traverse the array
2. Swap elements until each positive number is placed in its correct index
3. Traverse again:

   * First index where `nums[i] != i + 1` → answer is `i + 1`
4. If all positions are correct → answer is `n + 1`

---

## 🧾 Solution (Python)

```python id="p7k3zr"
class Solution:
    def firstMissingPositive(self, nums: List[int]) -> int:
        n = len(nums)

        for i in range(n):
            while (
                1 <= nums[i] <= n and
                nums[nums[i] - 1] != nums[i]
            ):
                correct = nums[i] - 1
                nums[i], nums[correct] = nums[correct], nums[i]

        for i in range(n):
            if nums[i] != i + 1:
                return i + 1

        return n + 1
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:** O(N)
* **Space Complexity:** O(1)

---

## 🚀 Key Insight

By placing each number in its correct index position, the first mismatch directly gives the missing positive integer.

---

## ⚠️ Edge Cases

* Negative numbers
* Duplicates
* Missing number greater than array length
* Empty array

---

## 🏷️ Tags

`Array` `Hashing`
