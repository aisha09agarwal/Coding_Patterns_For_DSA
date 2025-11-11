# Pattern 1: Sliding Window

### Max Sum Subarray of size K

https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1

> Given an array, find the max sum of all contiguous subarrays of size `K` in it.

Lets understand this problem with a real input:

`Array: [100, 200, 300, 400], k = 2`

````js
class Solution {
    public int maxSubarraySum(int[] arr, int k) {
        
        int sum = 0, max = 0;
        for(int i=0; i<k; i++){
            sum += arr[i];
        }
        max = sum;
        int j = 0;
        for(int i=k; i<arr.length; i++,j++){
            sum += (arr[i] - arr[j]);
            if(max < sum){
                max = sum;
            }
        }
        return max;
    }
}
````
