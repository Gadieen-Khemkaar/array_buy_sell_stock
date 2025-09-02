
# 📈 Best Time to Buy and Sell Stock (LeetCode 121)

## 📝 Problem Statement

You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day.

You want to maximize your profit by choosing a **single day to buy** one stock and choosing a **different day in the future to sell** that stock.

Return the maximum profit you can achieve. If no profit is possible, return `0`.

---

## 💡 Approach

The naive solution compares all pairs of days `(i, j)` where `i < j`:

* Buy on day `i`, sell on day `j`.
* Compute profit = `prices[j] - prices[i]`.
* Track the maximum profit across all pairs.

This brute-force approach has:

* **Time Complexity:** `O(n²)`
* **Space Complexity:** `O(1)`

It works for small arrays but is inefficient for large inputs.

---

## 🚀 Optimized Approach

We can solve the problem in **O(n)** by keeping track of:

1. **Minimum price so far** (best day to buy up to today).
2. **Maximum profit so far** (best result if selling today).

At each step:

* Update `minPrice` = minimum price seen so far.
* Update `maxProfit` = maximum of current `maxProfit` and `(currentPrice - minPrice)`.

This guarantees only one pass through the array.

---

## 📦 Code

### Brute Force (O(n²)):

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int currProfit = 0;
        int maxprofit = 0;
        for(int i = 0; i < prices.size(); i++) {
            for(int j = i + 1; j < prices.size(); j++) {
                currProfit = prices[j] - prices[i];
                maxprofit = max(maxprofit, currProfit);
            }
        }
        return maxprofit;
    }
};
```

### Optimized (O(n)):

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int minPrice = INT_MAX;
        int maxProfit = 0;

        for(int price : prices) {
            minPrice = min(minPrice, price);
            maxProfit = max(maxProfit, price - minPrice);
        }
        return maxProfit;
    }
};
```

---

## ✅ Example

Input:

```
prices = [7,1,5,3,6,4]
```

Steps:

* Buy at 1, Sell at 6 → Profit = 5
* No other pair gives higher profit.

Output:

```
5
```

---

## ⚡ Complexity

* **Time:** O(n)
* **Space:** O(1)

