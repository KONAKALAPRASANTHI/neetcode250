# 🧩 Subarray Sum Equals K

## 📖 Problem Statement

Given an integer array `nums` and an integer `k`, return the total number of subarrays whose sum equals `k`.

A subarray is a contiguous non-empty sequence of elements within an array.

---

## 🔍 Example

**Input:**

```id="x7p2mq"
nums = [2,-1,1,2], k = 2
```

**Output:**

```id="m4z9ld"
4
```

**Explanation:**
The subarrays with sum equal to `2` are:

* `[2]`
* `[2,-1,1]`
* `[-1,1,2]`
* `[2]`

---

## 💡 Description

We use a **Prefix Sum + HashMap** approach.

### Key Idea

If:

```id="r8v3tk"
current_sum - previous_sum = k
```

Then:

```id="k1x6pd"
previous_sum = current_sum - k
```

So, for each prefix sum:

* Check if `(current_sum - k)` already exists in the hashmap
* If yes, add its frequency to the answer

The hashmap stores:

* `prefix_sum → frequency`

---

## 🧾 Solution (Python)

```python id="p5n8zr"
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        prefix_count = {0: 1}
        current_sum = 0
        count = 0

        for num in nums:
            current_sum += num

            if current_sum - k in prefix_count:
                count += prefix_count[current_sum - k]

            if current_sum in prefix_count:
                prefix_count[current_sum] += 1
            else:
                prefix_count[current_sum] = 1

        return count
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:** O(N)
* **Space Complexity:** O(N)

---

## 🚀 Key Insight

Using prefix sums allows us to quickly determine how many previous subarrays can form the required sum.

---

## ⚠️ Edge Cases

* Negative numbers in array
* Multiple overlapping subarrays
* `k = 0`

---

## 🏷️ Tags

`Array` `HashMap` `Prefix Sum`
