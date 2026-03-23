# Calling a Helper Function to give custom Parameters to the Function

```bash
class Solution {
    public int rob(int[] nums) {
        int[] dp_array = new int[nums.length];
        
        return helper(nums,0, dp_array);
    }

    private int helper(int nums[], int i, int dp_array[]){
        
        return dp_array[i] = Math.max(take,skip);
    }
}
```