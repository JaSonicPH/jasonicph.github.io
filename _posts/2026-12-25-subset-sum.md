---
layout: post
title: "Subset Sum in O(S)"
date: 2026-12-25
tag: MATH
excerpt: I show how we can solve subset sum in O(S), with a lot more motivation than what was given in the Um_nik blog.
---

Let me start off by saying Merry Christmas! I'm currently on a vacation trip in the province, and have been enjoying life here in Catanduanes. Enough of that, competitive programming got a really cool Christmas present this year!

Yesterday, we got a proof that the subset sum problem could be solved in $O(S)$, linear to the maximum sum attainable. Normally, this wouldn't be that big of a deal --- we've been getting proofs left and right on big theorems and conjectures. However, the fact that a human was able to string together insights to solve this is beyond me.

Also, I would put the credits at the end, but I realize that this might be misinterpreted as my idea. This isn't.

I am repeating what [Um_nik's blog](https://codeforces.com/blog/entry/160077) says, with the exception that I added my own insights that allow the algorithm to make more sense (or at least have more motivation). No offense to Um_nik, I believe that this (again) is remarkable, but I want to make sure that I understand the algorithm myself. So I wrote this as a sort of "from zero" tutorial.

## Renaming
First, we rename the values in the array to **coin values**, and the sum of the subset itself $\sum a_i$ to be the **total value.** Then, the problem is as follows:

> Given $n$ coins, each of which have some *value* $a_i$, find a subset of these coins such that their *total value* is exactly $C$. We assume that $\sum a_i = S$.

For example, if $a = \[3, 3, 4, 5\]$, we can make the sum 11 using two 3's and one 5, but we cannot make 13 nor 14, no matter how we try. We can make 15 though, since the total of the entire array is exactly 15.

There exist algorithms that solve this problem in $O(nC)$. However, recently there has been an algorithm that solves it in $O(S)$. 

## First steps
First, lets show a standard subset sum algorithm. This was taken from the CF blog itself, with added comments:
```cpp
const int N = (int)1e6 + 7; // maximum value of N
const int INF = (int)1e6 + 7; // large value
int dp[N];
int a[N];
int n;

void subsetSum() {
    int S = 0;
    
    for (int i = 1; i <= n; i++) S += a[i];
    // S is now the "maximum sum" per se

    for (int X = 0; X <= S; X++) dp[X] = INF;

    dp[0] = 0;
    // we can create the zero-sum subarray using none of the coins

    for (int i = 1; i <= n; i++) {
        for (int X = a[i]; X <= S; X++) { // for each sum X
            if (dp[X] == INF && dp[X - a[i]] < i) {
                // if we can make sum X - a[i] and we havent made sum X, we create the sum
                dp[X] = i;
            }
        }
    }
}
```

Note: the arrays are one-indexed.

Notably, $\text{dp}[X]$ is the value of $i$ such that we can create $X$ using only the first $i$ coins. This algorithm runs in $O(N\cdot S)$.

Again, $a_i$ is now referred to as a "coin value," whereas the value of a possible subset sum is referred to as a "total value."

## Algorithm proper
Let $U_i$ be the *universal set* of total values that can be created using strictly the first $i$ coins. Then, let $N_i$ be the *new set* of total values that can be made after adding the $i$th coin. Also, let $Q_i$ be the total value of the first $i$ coins. Symbolically:

- $U_i = \{x\ \vert\ \text{dp}[x] \le i\}$
	- Clearly, $U_0 = \{0\}, U_1 = \{0, a_1\}$.
- $N_i$ = $U_i \backslash U_{i-1}$ for $i \ge 1$. 
	- Clearly, $N_1 = \{a_1\}$. *We assume $i \ge 2$ for the rest of the proof.*
	- **Notably, all $N_i$ are disjoint.**
- $Q_i = \sum_{j=1}^i a_j$.

The idea of the algorithm is to try to find all of the $N_i$ sets in time proportional to their size ($O(N_i)$ for all $i$). Since $O(\sum \lvert N_i\rvert) = O(S)$ due to $N_i$ being disjoint, this solution would theoretically be $O(S)$. However, I'll instead aim for $O(\sum \lvert N_{i-1}\rvert + \lvert N_i \rvert)$, which is still $O(S)$.

## The main theorem
**Theorem:** For every $i \ge 2$, let $M = \sum_{j=1}^{i-1} a_j$. $N_i$ can be turned into several *arithmetic progressions* such that the first term is some $x \in \{p+a_{i-1}, M + a_i - p \vert p \in N_{i-1} \}$, and the common difference is $a_{i-1}$.

## Analyzing $N_i$
Let's magically assume that I have the answer $N_i$. I will show that there's a way to "reverse engineer" all elements in $N_i$ using only the elements in $N_{i-1}$.

Choose an arbitrary element $y$ in $N_i$. Then, keep subtracting $a_{i-1}$ from $y$ *as long as we are still in $N_i$*, until we can no longer reduce its value while satisfying the condition. Let this final element be $x$. Symbolically:
$$
\{y, y - a_{i-1}, y - 2a_{i-1}, \cdots, x\}\subseteq N_i$$
where $x = y - ka_{i-1}$ for some $k \ge 0$. We know that this $x$ is unique for each time we choose $y$ since $a_{i-1} > 0$ and $N_i$ contains only non-negative integers. By definition:

- $x \in N_i$
- $x - a_{i-1} \notin N_i$

Notice that if we were able to generate all potential $x$'s from $N_{i-1}$, then we would also be able to generate $N_i$ since each element has a "generator" by this process. I show the way the blog describes finding all of the possible $x$'s.

## Finding $x$'s
Since $x - a_{i-1} \notin N_i$, one of the conditions we defined must fail. Either:

- *it was already representable* before the $i$th coin ($x - a_{i-1} \in U_{i-1}$)
- *it never was representable, and still isnt* ($x - a_{i-1} \notin U_{i-1}$)

### Case 1, $x - a_{i-1} \in U_{i-1}$.
For the sake of contradiction, assume $x - a_{i-1}$ is also in $U_{i-2}$. Naturally, by processing coin $i-1$, $(x - a_{i-1}) + a_{i-1} = x$ is in $U_{i-1}$. However, we assumed that $x \in N_i \Rightarrow x \notin U_{i-1}$, contradiction.

Therefore, $x - a_{i-1} \in U_{i-1}$ and $x - a_{i-1} \notin U_{i-2}$, which means that $x - a_{i-1} \in N_{i-1}$. Thus, for all elements $p \in N_{i-1}$, **$x$ can be $p + a_{i-1}$.**

### Case 2, $x - a_{i-1} \notin U_{i-1}$.
Since $x - a_{i-1}$ isn't in $U_{i-1}$ and isn't in $N_i$, it also isn't in $U_i$ by extension. That means that we couldn't form it from adding $a_i$, meaning that $x - a_{i-1} - a_i \notin U_{i-1}$ as well. At the same time, we also know that since $x \in N_i$, then $x - a_i \in U_{i-1}$.

Due to the nature of subset sums, if $x$ is in $U_{i-1}$, then $Q_{i-1} - x$ is also in $U_{i-1}$ (take the complement of the subset that creates $x$, and you'll create the sum of all elements minus $x$).

Let $M = Q_{i-1}$. Take the complement of both $x-a_{i-1}-a_i$ and $x-a_i$.

- $M - (x-a_{i-1}-a_i) \notin U_{i-1}$, rearranging gives $(M - x + a_i) + a_{i-1} \notin U_{i-1}$.
- $M - (x - a_i) \in U_{i-1}$, rearranging gives $(M-x+a_i)\in U_{i-1}$.

*By the same logic as the first case (notice that $M - x + a_i$ is the equivalent of $x - a_{i-1}$ in this case) we can find that $M - x + a_i$ must be in $N_{i-1}$.* Thus, for all $p\in N_{i-1}$, **$x$ can be $Q_{i-1} + a_i - p$.**

### Proving $M-x+a_i \in N_{i-1}$
I've added this for added clarity, in case the previous assumption was not enough. For the sake of contradiction, assume that $M-x+a_i \in U_{i-2}$. Then, $M-x+a_i+a_{i-1} \in U_{i-1}$ by processing the $i-1$-th coin, which is a contradiction. Therefore, $M-x+a_i\notin U_{i-2}$, which means that $M-x+a_i \in N_{i-1}$.

## Finalization
We note the following:

- We can generate all potential $x$ values in $O(|N_{i-1}|)$ time.
- We can generate all potential values in $N_i$ in $O(|N_i|)$ time.

This is the $O(\lvert N_{i-1} \rvert + \lvert N_{i} \rvert)$ algorithm. We've already shown that it runs in $O(S)$, therefore subset sum is solvable in $O(S)$.

## Code

Here's how I'd write the $O(S)$ algorithm, using the ideas I've given.

```cpp
const int N = (int)1e6 + 7; // maximum value of N
const int INF = (int)1e6 + 7; // large value
int dp[N];
int a[N];
int n;

void subsetSum_better() {
    int S = 0;
    for(int i = 1; i <= n; i++) S += a[i];
    for(int i = 0; i <= S; i++) dp[i] = INF;

    dp[0] = 0;
    dp[a[1]] = 1;

    int M = a[1];
    vector<int> n_prev = {a[1]}, n_now;
    
    for(int i = 2; i <= n; i++) {
        n_now = vector<int>(); // N_i = {}

        for(auto p : n_prev) { // for every value in N_{i-1}
            for(auto x : {p + a[i-1], M + a[i] - p}) { // the two important values we have to check for x
                while(x >= a[i] and x <= M + a[i] and dp[x] == INF and dp[x - a[i]] < i) {
                    // while x is still a theoretically doable sum
                    // and we havent made x
                    // and x - a[i] has been made before
                    n_now.push_back(x);
                    dp[x] = i;
                    x += a[i-1]; // N_i forms arithmetic progressions
                }
            }
        }
        n_prev = n_now;
        M += a[i];
    }
}
```

## Final words

I'm still baffled that this is a proof stitched together by a human. I guess the only thing that takes from it is the fact that part of the research was aided by ChatGPT. Still, this algorithm is novel and surprisingly clean for how it is. Perhaps humans will prevail?