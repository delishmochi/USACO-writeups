---
title: Irreducible Anagrams (Codeforces 1291D)
---

# Irreducible Anagrams

[Problem statement](https://codeforces.com/contest/1291/problem/D)

An anagram `t` of `s` is reducible if both can be cut into the same number (at least 2) of pieces such that each piece of `t` is an anagram of the corresponding piece of `s`. For each query, determine whether a given substring has an irreducible anagram.

## Solution

First, we characterize all strings that do not have an irreducible anagram; this is effectively a USAMO 1/4 combo problem. Note that `t` is reducible exactly when a single cut works: some proper nonempty prefix of `t` is an anagram of the prefix of `s` of the same length.

**Claim.** The strings without an irreducible anagram are exactly those of the form `a[ab]*a`, where `a` and `b` are arbitrary characters. That is, they have length at least 2, identical first and last characters, and at most two distinct characters.

**Proof.** Let `s` have length `n` and first character `a`.

*Case 1: `n = 1`.* The string is trivially an irreducible anagram of itself.

*Case 2: the first and last characters differ.* Form `t` by moving all copies of `a` to the end. Every nonempty prefix of `s` contains an `a`, so a matching prefix of `t` must reach into its final block of `a`s. What remains of `t` after the cut is then all `a`s, so the same must be true of `s`. But `s` does not end in `a`, so there is no proper cut and `t` is irreducible.

![Case 2 example: s = abacb and t = bcbaa, with the number of a's in each prefix](images/cfIrreducibleAnagrams-case2.svg)

*Case 3: the first and last characters are both `a`, and there are at least two other characters.* Let `b` be the last character of `s` that isn't `a`, and let `c` be a third character. Form `t` by placing all copies of `b` at the start, then any remaining characters, then all copies of `a`, and finally one `c` at the end. Since `s` does not start with `b`, the numbers of `b`s in the two prefixes can only match once both contain every `b`. After the last `b`, `s` has only `a`s left, so whatever remains of `s` after the cut is all `a`s. But what remains of `t` ends in `c`, so no proper cut works and `t` is irreducible.

![Case 3 example: s = abcbaa and t = bbaaac, with the number of b's in each prefix](images/cfIrreducibleAnagrams-case3.svg)

*Case 4: `n ≥ 2`, the first and last characters are both `a`, and there are at most two distinct characters.* Let `t` be any anagram of `s`. If `t` starts or ends with `a`, cutting off that character shows it is reducible. Otherwise, `t` starts and ends with `b`. Let `f(x)` be the number of `a`s in the first `x` characters of `s` minus the number in the first `x` characters of `t`. Then `f(1) = 1` and `f(n-1) = -1`, and `f` changes by at most 1 at each step, so by a discrete IVT `f(x) = 0` for some `1 < x < n-1`. The number of `a`s matches there, and since there are only two characters, so does the number of `b`s. Thus `t` is always reducible. ∎

The subsequent implementation is trivial, besides calculating prefix sums of the 26 character frequencies to count the distinct characters in any substring in O(26). The total time is O(26(n + q)).

## Code

```java
import java.io.*;
import java.util.*;

public class cfIrreducibleAnagrams {
    public static void main(String[] args) throws IOException {
        BufferedReader br =  new BufferedReader(new InputStreamReader(System.in));
        PrintWriter pw = new PrintWriter(System.out);
        String s = br.readLine();
        int n = s.length();
        int[][] pCounter = new int[n+1][26];
        for (int i = 0; i < n; i++) {
            pCounter[i+1] = Arrays.copyOf(pCounter[i], 26);
            pCounter[i+1][s.charAt(i) - 'a']++;
        }

        int q = Integer.parseInt(br.readLine());
        for (int asdf = 0; asdf < q; asdf++) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            int l = Integer.parseInt(st.nextToken()) - 1;
            int r = Integer.parseInt(st.nextToken()) - 1;
            boolean hasIrreducible = false;

            if (l == r || s.charAt(l) != s.charAt(r)) {
                hasIrreducible = true;
            } else {
                int nonzeroCt = 0;
                int[] lCounter = pCounter[l];
                int[] rCounter = pCounter[r+1];
                for (int i = 0; i < 26; i++) {
                    if (lCounter[i] < rCounter[i]) {
                        nonzeroCt++;
                        if (nonzeroCt > 2) {
                            hasIrreducible = true;
                            break;
                        }
                    }
                }
            }
            pw.println(hasIrreducible ? "Yes" : "No");
        }

        pw.close();
    }
}
```
