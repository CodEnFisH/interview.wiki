# Problem
[Source](http://www.mitbbs.com/article_t/JobHunting/32856675.html)

There is an array b[] of int from 1 to n. Given another array a[] of int, a[i] = num of larger elements than b[i] on the right of idx i in array b. Restore the array b.

# Idea
Using BF, we can scan from last to first in a. Put the element in appropriate position according to how many elements are larger to the right. It's like insert sort. But it's O(n^2).

The problem of this method is that we need linear time to put element to the right position. Instead, we can use BST to achieve log time order maintenance. So the optimized algo will be O(nlogn).
  
Now the only problem is to find a data structure to support "insert the k-th largest/smallest element into the tree" operation in logN time instead of linear time. Linear structure is not suitable, array requires moving data, link list requires linear time to access. We can use a BST with some augmentation. Keeping the size of the subtrees in each node will do the trick.

# Code

```Java
class TreeNode {
    int val;
    TreeNode left, right;
    public TreeNode(int val){
        this.val = val;
        this.leftSize = 0;
    }

    // augmentation
    int leftSize;
    int rightSize;
}
class BST {
    TreeNode root;
    public BST(){
    }

    // insert the k-th smallest element into the bst
    // k is 1-based, v is assosiated value
    public void insertKth(int k, int v){
        if(root == null) {
            root = new TreeNode(v);
            return;
        }
        insertKth(root, k, v);
    }
    private void insertKth(TreeNode root, int k, int v){
        if(k == 1) {
            while(root.left != null){
                root.leftSize++;
                root = root.left;
            }
            root.left = new TreeNode(v);
            root.leftSize = 1;
            return;
        }
        if(k == root.leftSize + root.rightSize + 2){
            while(root.right != null){
                root.rightSize++;
                root = root.right;
            }
            root.right = new TreeNode(v);
            root.rightSize = 1;
            return;
        }
        if(root.leftSize < k - 1){
            insertKth(root.right, k - root.leftSize - 1, v);
            root.rightSize++;
        } else {
            insertKth(root.left, k, v);
            root.leftSize++;
        }
    }

    public void dfs(TreeNode root, LinkedList<Integer> result){
        if(root == null) return;
        dfs(root.left, result);
        result.add(root.val);
        dfs(root.right, result);
    }
}

public class RecoverCounterArray {
    public void recover(int[] a){
        int n = a.length;
        BST tree = new BST();
        for(int i = n-1; i >= 0; i--){
            tree.insertKth(a[i] + 1, i );
        }
        LinkedList<Integer> ret = new LinkedList<Integer>();
        tree.dfs(tree.root, ret);
        int[] b = new int[n];
        for(int i = 0; i < n; i++){
            b[ret.get(i)] = n - i;
        }
        System.out.println(Arrays.toString(b));
    }
}
```