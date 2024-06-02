# Welcome to the TwoSum-LeetCode wiki!

## 1. Two Sum 

### Problem Statment: <br>
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target. <br>
You may assume that each input would have exactly one solution, and you may not use the same element twice. <br>
You can return the answer in any order.


### Example:

Input: nums = [2,7,11,15], target = 9  <br>
Output: [0,1] <br>
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].
 

### Constraints:

1. 2 <= nums.length <= 104 <br>
2. -109 <= nums[i] <= 109 <br>
3. -109 <= target <= 109 <br>
4. Only one valid answer exists

### Follow-up:

Can you come up with an algorithm that is less than O(n2) time complexity?

### Possible Solutions: 

This problem can be solved using many methods.  <br>
1. Using brute force, we can compare sum of each index with the rest of the indices of the array to compare it with the target and return the indices.  <br> Note: This solution will give us a time complexity of O(n^2) <br>
2. Using hash maps, this solution is attached in the repository. This solution will work with a time complexity of O(n) 
 
### Output Screenshot:

![image](https://github.com/BilalSubhani/TwoSum-LeetCode/assets/139504369/ff84092f-df8f-448d-b54d-f2d66bb1211b)

### Run time

![image](https://github.com/BilalSubhani/TwoSum-LeetCode/assets/139504369/1b297c88-f7f6-46cb-a5cd-5b08893affc5)


