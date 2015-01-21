# Problem description
http://www.fgdsb.com/2015/01/19/jump-river/

# Idea: 
BF is obviously 2^n. This is a hint that we should use DP to optimize.
Let f[k] be the minimum jumps to position k. Then the status f[k + 1...n-1] only depends on k (subproblem)

At position k we have two options: either increase speed by 1 or keep the current speed, this add anther dimension to the problem, so the status becomes f[k, v], where v is the speed.

State transition: f[k, v] = min{f[k - v] + 1}, v belongs to range [1, k]

# Code  
```Java
int minJump(boolean[] stones){
    int n = stones.length;
    int[][] f = new int[n][n]; 
}
```
	



   
