# DSA

[Constraints to Complexity Mapping](constraints-to-complexity.md)

| **Problem / Lesson** | **Difficulty** |
| --- | --- |
| **Two Pointers (7 problems)**
100% | **Lesson** |
| Container With Most Water | **Medium** |
| Two Sum (Sorted Array) | **Medium** |
| 3-Sum | **Medium** |
| Triangle Numbers | **Medium** |
| Move Zeroes | **Easy** |
| Sort Colors | **Medium** |
| Trapping Rain Water | **Hard** |
| **Sliding Window (5 problems)**
100% | **Lesson** |
| Maximum Sum of Subarrays of Size K | **Easy** |
| Max Points You Can Obtain From Cards | **Medium** |
| Max Sum of Distinct Subarrays Length k | **Medium** |
| Longest Substring Without Repeating Characters | **Medium** |
| Longest Repeating Character Replacement | **Medium** |
| **Intervals (5 problems)**
100% | **Lesson** |
| Can Attend Meetings | **Easy** |
| Insert Interval | **Medium** |
| Non-Overlapping Intervals | **Medium** |
| Merge Intervals | **Medium** |
| Employee Free Time | **Hard** |
| **Stack (5 problems)**
100% | **Lesson** |
| Valid Parentheses | **Easy** |
| Decode String | **Medium** |
| Longest Valid Parentheses | **Hard** |
| Daily Temperatures | **Medium** |
| Largest Rectangle in Histogram | **Hard** |
| **Linked List (5 problems)**
100% | **Lesson** |
| Linked List Cycle | **Easy** |
| Palindrome Linked List | **Easy** |
| Remove Nth Node From End of List | **Medium** |
| Reorder List | **Medium** |
| Swap Nodes in Pairs | **Medium** |
| **Binary Search (5 problems)**
40% | **Lesson** |
| Apple Harvest (Koko Eating Bananas) | **Medium** |
| Search in Rotated Sorted Array | **Medium** |
| Split Array Largest Sum | **Hard** |
| Kth Smallest Element in a Sorted Matrix | **Medium** |
| Minimum Shipping Capacity | **Medium** |
| **Heap (5 problems)**
60% | **Lesson** |
| Kth Largest Element in an Array | **Medium** |
| K Closest Points to Origin | **Medium** |
| Find K Closest Elements | **Medium** |
| Merge K Sorted Lists | **Hard** |
| Find Median from Data Stream | **Hard** |
| **Depth-First Search (13 problems)**
100% | **Lesson** |
| Maximum Depth of Binary Tree | **Easy** |
| Path Sum | **Easy** |
| Validate Binary Search Tree | **Medium** |
| Calculate Tilt | **Easy** |
| Diameter of a Binary Tree | **Easy** |
| Path Sum II | **Medium** |
| Longest Univalue Path | **Medium** |
| Copy Graph | **Easy** |
| Graph Valid Tree | **Medium** |
| Flood Fill | **Easy** |
| Number of Islands | **Medium** |
| Surrounded Regions | **Medium** |
| Pacific Atlantic Water Flow | **Medium** |
| **Breadth-First Search (8 problems)**
100% | **Lesson** |
| Level Order Sum | **Easy** |
| Rightmost Node | **Medium** |
| Zigzag Level Order | **Medium** |
| Maximum Width of Binary Tree | **Medium** |
| Minimum Knight Moves | **Medium** |
| Rotting Oranges | **Medium** |
| 01-Matrix | **Medium** |
| Bus Routes | **Hard** |
| **Backtracking (6 problems)**
100% | **Lesson** |
| Word Search | **Medium** |
| Subsets | **Medium** |
| Generate Parentheses | **Medium** |
| Combination Sum | **Medium** |
| Palindrome Partitioning | **Medium** |
| N-Queens | **Hard** |
| **Graphs (6 problems)**
33% | **Lesson** |
| Course Schedule | **Medium** |
| Course Schedule II | **Medium** |
| Network Delay Time | **Medium** |
| Cheapest Flights Within K Stops | **Medium** |
| Path With Minimum Effort | **Medium** |
| Find City with Fewest Reachable | **Medium** |
| **Dynamic Programming (10 problems)**
10% | **Lesson** |
| Counting Bits | **Easy** |
| Decode Ways | **Medium** |
| Unique Paths | **Medium** |
| Maximal Square | **Medium** |
| Longest Increasing Subsequence | **Medium** |
| Word Break | **Medium** |
| Maximum Profit in Job Scheduling | **Medium** |
| Paint House | **Medium** |
| Paint House II | **Hard** |
| Minimum Window Subsequence | **Hard** |
| **Greedy Algorithms (5 problems)**
0% | **Lesson** |
| Best Time to Buy and Sell Stock | **Easy** |
| Gas Station | **Medium** |
| Jump Game | **Medium** |
| Jump Game II | **Medium** |
| Partition Labels | **Medium** |
| **Trie (2 problems)**
0% | **Lesson** |
| Implement Trie Methods | **Medium** |
| Prefix Matching | **Medium** |
| **Prefix Sum (2 problems)**
0% | **Lesson** |
| Count Vowels in Substrings | **Medium** |
| Subarray Sum Equals K | **Medium** |
| **Matrices (3 problems)**
0% | **Lesson** |
| Spiral Matrix | **Medium** |
| Rotate Image | **Medium** |
| Set Matrix Zeroes | **Medium** |

How to solve DP:

```java
class Solution {
    public int rob(int[] nums) {
        // recursion (top down)
        // memoization (top down approach, starts from largest input / main target and works down the base cases -> n-1 to 0)
            // dp initializtion is step 1. int[]dp filled with -1 & pass dp to the function
            // below base if dp[i] is already calculated return dp[i]
            // before return fill dp[i]
        // tabulation (bottom up, starts from base and ends to largest input / main target)
        // space optimization

        // pick - not pick

        // recursion & memoization
        // int n = nums.length;
        // int[] dp = new int[nums.length];
        // for (int i = 0; i < n; i++) {
        //     dp[i] = -1;
        // }
        // return rob(nums, n - 1, dp);

        return robTab(nums);
    }

    int rob(int[] nums, int i, int[] dp) {
        // base condition
        if (i < 0) {
            return 0;
        }

        if (dp[i] != -1) {
            return dp[i];
        }
        
        // int pick = nums[i] + rob(nums, i - 2);
        // int notPick = rob(nums, i - 1);
        int pick = nums[i] + rob(nums, i - 2, dp);
        int notPick = rob(nums, i - 1, dp);
        dp[i] = Math.max(pick, notPick);
        return dp[i];
    }

    int robTab(int[] nums) {
        int[] dp = new int[nums.length];
        // no need to do arrays.fill -1, as in tabulation dp should be initialized to 0
        if (nums.length == 1) {
            return dp[0] = nums[0];
        }

        if (nums.length == 2) {
            return dp[1] = Math.max(nums[0], nums[1]);
        }

        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);

        // System.out.println(Arrays.toString(dp));
        for (int i = 2; i < nums.length; i++) {
            int pick = nums[i] + dp[i - 2];
            int notPick = dp[i - 1];
            dp[i] = Math.max(pick, notPick);
            
            // System.out.println( i+ ""+ Arrays.toString(dp));
        }
        return dp[nums.length - 1];
    }
}
```