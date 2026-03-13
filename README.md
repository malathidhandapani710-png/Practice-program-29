class Solution:
    def minJumps(self, arr):
        n = len(arr)
        
        # If the first element is 0, we can't move anywhere
        if n <= 1:
            return 0
        if arr[0] == 0:
            return -1
        
        max_reach = arr[0]
        current_end = arr[0]
        jumps = 1
        
        # We don't need to process the last element because 
        # reaching it is the goal.
        for i in range(1, n - 1):
            # Update the farthest point we can reach
            max_reach = max(max_reach, i + arr[i])
            
            # If we've reached the end of the range for the current jump
            if i == current_end:
                jumps += 1
                current_end = max_reach
                
                # If current_end is stuck at 'i', we can't move forward
                if current_end <= i:
                    return -1
                    
        return jumps if current_end >= n - 1 else -1
