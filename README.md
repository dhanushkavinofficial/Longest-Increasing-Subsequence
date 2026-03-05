# Longest-Increasing-Subsequence
🔥 Problem: Longest Increasing Subsequence (Hard Version – O(n log n))
Problem

Given an integer array nums, return the length of the longest strictly increasing subsequence.

A subsequence is a sequence that can be derived from an array by deleting some elements without changing the order.

Example

Input

nums = [10,9,2,5,3,7,101,18]

Output

4

Explanation
The longest increasing subsequence is:

[2,3,7,101]

Length = 4

🚀 Efficient Approach (Binary Search + Greedy)

Instead of checking all subsequences (which is exponential), we maintain a temporary array tails.

Idea:

tails[i] = smallest possible tail of an increasing subsequence of length i+1

Use binary search to place elements

Time Complexity:

O(n log n)
