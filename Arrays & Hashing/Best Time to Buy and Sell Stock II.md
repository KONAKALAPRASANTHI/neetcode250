# 🧩 Best Time to Buy and Sell Stock II

## 📖 Problem Statement

You are given an integer array `prices` where `prices[i]` is the price of a stock on the `iᵗʰ` day.

You may:

* Buy and/or sell the stock on the same day
* Perform as many transactions as you want
* Hold at most one share at a time

Return the maximum profit you can achieve.

---

## 🔍 Example

**Input:**

```id="q8v2mk"
prices = [7,1,5,3,6,4]
```

**Output:**

```id="z4x9tp"
7
```

**Explanation:**

* Buy at `1`, sell at `5` → profit = `4`
* Buy at `3`, sell at `6` → profit = `3`

Total profit = `7`

---

## 💡 Description

We use a **greedy approach**:

* Whenever the price increases from one day to the next, we take the profit
* Add all positive differences

This works because multiple small profits together equal the maximum possible profit.

---

## 🧾 Solution (Python)

```python id="m3p7ld"
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        profit = 0

        for i in range(1, len(prices)):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]

        return profit
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:** O(N)
* **Space Complexity:** O(1)

---

## 🚀 Key Insight

Every increasing price segment contributes to the final maximum profit, so we simply accumulate all positive gains.

---

## ⚠️ Edge Cases

* Strictly decreasing prices → profit = 0
* Single day → profit = 0
* Continuous increasing prices → one large cumulative profit

---

## 🏷️ Tags

`Array` `Greedy`
