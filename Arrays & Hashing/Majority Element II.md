# 🧩 Majority Element II

## 📖 Problem Statement

Given an integer array `nums` of size `n`, find all elements that appear more than ⌊ `n / 3` ⌋ times.

You may return the result in any order.

---

## 🔍 Example

**Input:**

```id="m8v2qp"
nums = [5,2,3,2,2,2,2,5,5,5]
```

**Output:**

```id="x4z9ld"
[2,5]
```

---

## 💡 Description

This problem is solved using an extended version of the **Boyer-Moore Voting Algorithm**.

### Key Observation

There can be at most **2 elements** that appear more than `n / 3` times.

### Approach

1. Find two potential candidates using voting logic
2. Verify whether they actually occur more than `n / 3` times

This allows solving the problem in linear time with constant extra space.

---

## 🧾 Solution (Python)

```python id="k7p3vr"
class Solution:
    def majorityElement(self, nums: List[int]) -> List[int]:
        count1, count2 = 0, 0
        candidate1, candidate2 = None, None

        for num in nums:
            if candidate1 == num:
                count1 += 1
            elif candidate2 == num:
                count2 += 1
            elif count1 == 0:
                candidate1 = num
                count1 = 1
            elif count2 == 0:
                candidate2 = num
                count2 = 1
            else:
                count1 -= 1
                count2 -= 1

        result = []

        if nums.count(candidate1) > len(nums) // 3:
            result.append(candidate1)

        if candidate2 != candidate1 and nums.count(candidate2) > len(nums) // 3:
            result.append(candidate2)

        return result
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:** O(N)
* **Space Complexity:** O(1)

---

## 🚀 Key Insight

At most two elements can appear more than `n / 3` times, so tracking two candidates is sufficient.

---

## ⚠️ Edge Cases

* Empty array
* Only one majority element
* No repeated elements

---

## 🏷️ Tags

`Array` `Greedy`
