# Problem description
http://www.fgdsb.com/2015/01/19/jump-river/

# Idea: 
BF is obviously 2^n. This is a hint that we should use DP to optimize.
Let f[k] be the minimum jumps to position k. Then the status f[k + 1...n-1] only depends on k (subproblem)

At position k we have two options: either increase speed by 1 or keep the current speed, this add anther dimension to the problem, so the status becomes f[k, v], where v is the speed.

State transition: better to use recursive + memorization, since it might be harder to enum all possible v

# Code  
```Java
int getMinJump(int pos, int v, boolean[] stones, int[][] f){
    if(pos >= stones.length) return Integer.MAX_VALUE;
    if(!stones[pos]){
        f[pos][v] = Integer.MAX_VALUE;
        return f[pos][v];
    } 
    if(f[pos][v] != -1) return f[pos][v];
    int min = Integer.MAX_VALUE;
    if(pos + speed < stones.length && stones[pos + v]){
        min = Math.min(getMinJump(pos + v, stones, f), min);
    }
    if(pos + speed + 1 < stones.length && stones[pos + v + 1]){
        min = Math.min(getMinJump(pos + v + 1, stones, f), min);
    }
    f[pos][v] = min == Integer.MAX_VALUE ? Integer.MAX_VALUE : min + 1;
    return f[pos][v];
}
```
	



   
