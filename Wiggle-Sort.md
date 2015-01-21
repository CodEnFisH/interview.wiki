# Problem
http://www.fgdsb.com/2015/01/20/special-sorting/

# Idea
Linear scan and put the new element in appropriate position. 
If fact there only __two__ cases that we need to reposition the element: 
* a[i-2] < a[i-1] && a[i] > a[i-1]
* a[i-2] > a[i-1] && a[i] < a[i-1]

# Code
```Java
void wiggleSort(int[] a){
    int n = a.length;
    if(n <= 1) return;
    if(a[0] > a[1]) {
        int tmp = a[1];
        a[1] = a[0];
        a[0] = tmp;
    }
    for(int i = 2; i < n; i++){
        if(a[i-2] < a[i-1]){
            if(a[i] > a[i-1]){
                int tmp = a[i];
                a[i] = a[i-1];
                a[i-1] = tmp;
            }
        } else {
            if(a[i] < a[i-1]){
                int tmp = a[i];
                a[i] = a[i-1];
                a[i-1] = tmp;
            }

        }
    }
}
```