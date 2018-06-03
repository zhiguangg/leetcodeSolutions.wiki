Welcome to the leetcodeSolutions wiki!

226. Invert Binary Tree
class Solution {
    public TreeNode invertTree(TreeNode root) {
        invert(root);
        return root;
    }
    private void invert(TreeNode node){
        if(node == null) return;
        TreeNode temp = node.left;
        node.left = node.right;
        node.right = temp;
        
        if(node.left != null){
            invert(node.left);
        }
        if(node.right != null){
            invert(node.right);
        }
    }
}

