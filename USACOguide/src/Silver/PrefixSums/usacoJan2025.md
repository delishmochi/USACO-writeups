---
title: Farmer John's Favorite Operation (USACO 2025 January Silver P2)
---

# Farmer John's Favorite Operation

[Problem statement](https://usaco.org/index.php?page=viewproblem2&cpid=1471)

Given `N` integers `a_i` and an integer `M`, choose `x` to minimize the number of ±1 operations needed to make every `a_i - x` divisible by `M`. Here `N` is at most 2·10<sup>5</sup> and `M` is at most 10<sup>9</sup>.

## Solution

Consider the cost that each `a_i` contributes, as a function of `x`. Its graph is always the same piecewise linear sawtooth, just shifted cyclically by `a_i mod M`.

![Cost of a single a_i as a function of x, for M = 10 and M = 9](images/usacoJan2025-sawtooth.svg)

The total cost is the sum of these graphs. Trying every `x` in O(M) is way too slow, but the total is also piecewise linear, so its minimum must occur at a pivot: a point where some sawtooth changes direction. Each `a_i` gives only two or three (mod `M`):

- `a_i`, where the slope changes by +2
- `a_i + M/2`, where it changes by -2 (`M` even), or `a_i + (M-1)/2` and `a_i + (M+1)/2`, where it changes by -1 each (`M` odd)

![Total cost for the first sample case, with its pivot points marked](images/usacoJan2025-total.svg)

These slope changes are effectively the second derivative. Store them in a `TreeMap` keyed by position, then sweep through the pivots in order, maintaining the current cost and slope, and take the smallest cost. (In fact, unless the total is constant, only pivots with a positive total change need checking, by the same logic as the usual second derivative test.)

This takes O(N log N), with the log factor coming from the `TreeMap`'s ordering. One could also sort the values `a_i mod M` and do the rest in O(N).

## Code

```java
import java.io.*;
import java.util.*;

public class usacoJan2025 {
    public static void main(String[] args) throws IOException {
        Scanner sc = new Scanner(System.in);
        PrintWriter pw = new PrintWriter(System.out);
        int t = sc.nextInt();
        for (int asdf = 0; asdf < t; asdf++) {
            int n = sc.nextInt();
            int m = sc.nextInt();
            boolean isOdd = (m & 1) == 1;

            // indexing is weird here since each derivative / level of delta -> +0.5 index
            // calculates initial cost at x = -1, initial delta between x = -1, 0, deltaDelta unshifted
            long cost = 0;
            long delta = 0;
            Map<Integer, Integer> deltaDelta = new TreeMap<>(); // delta_k,k+1 - delta_k-1,k = deltaDelta.get(k)
            for (int i = 0; i < n; i++) {
                int ind = sc.nextInt() % m;
                cost += Math.min(ind+1, m-ind-1);
                delta += Integer.signum(2*ind - (m-1));
                deltaDelta.merge(ind, 2, Integer::sum);
                int halfInd = (ind + m/2) % m;
                if (isOdd) {
                    deltaDelta.merge(halfInd, -1, Integer::sum);
                    deltaDelta.merge((halfInd+1) % m, -1, Integer::sum);
                } else {
                    deltaDelta.merge(halfInd, -2, Integer::sum);
                }
            }

            long min = cost;
            int prev = -1;
            for (Map.Entry<Integer, Integer> entry : deltaDelta.entrySet()) {
                int ind = entry.getKey();
                cost += delta * (ind - prev);
                delta += entry.getValue();
                if (cost < min) min = cost;
                prev = ind;
            }
            pw.println(min);
        }
        sc.close();
        pw.close();
    }
}
```
