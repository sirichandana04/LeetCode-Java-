Intuition

My initial thought was to find a number whose square is equal to or less than the given integer x. Since we need the integer part of the square root, we need the largest integer whose square does not exceed x.

Approach

We need to find the largest integer whose square is less than or equal to the given number x. Instead of checking every number one by one, we use Binary Search to reduce the search space.

Algorithm(Binary Search)

1)Initialize low = 0, high = x, and ans = 0.
2)Calculate the middle element using mid = low + (high - low) / 2.
3)Calculate the square using long square = (long) mid * mid.
4)We use long because mid * mid can exceed the maximum value an int can store (2,147,483,647). Using long prevents integer overflow and ensures the square is calculated correctly.
5)If square > x, move to the left half by updating high = mid - 1.
6)Otherwise, store mid in ans and search the right half by updating low = mid + 1.
7)Repeat until low > high.
Return ans, which contains the largest valid integer.

Complexity
Time complexity:O(log x)
Space complexity:O(1)
