# zero-to-optimal-cpp
Tracing the journey from brute-force to optimal time and space complexity across C++ DSA problems.

1. Two Sum (LeetCode #1)


The Question

Given an array of integers nums and an integer target, return the indices of the two numbers that add up to target.
• Each input has exactly one solution.
• You may not use the same element twice.
• Example: nums =, target = 9 → Output: [0, 1] (because 2 + 7 = 9).

The Approach (Hash Map)

1. Brute Force Idea: Use two nested loops to check every pair (i, j). This works, but takes O(n²) time.
2. Optimal Idea: As you walk through the array, ask: "What number do I need to pair with my current number to reach target?" That needed number is complement = target - nums[i].
3. Steps:
	• Create an unordered_map<int, int> to store {number : index} for elements you have already seen.
	• Loop through nums from i = 0 to n - 1.
	• Calculate complement = target - nums[i].
	• Check if complement exists in your map (seen.find(complement) != seen.end()).
	• If it exists, return {seen[complement], i}.
	• Otherwise, store seen[nums[i]] = i and move to the next element.
• Complexity: Time O(n) | Space O(n)
