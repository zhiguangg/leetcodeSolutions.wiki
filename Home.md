# Welcome to the leetcodeSolutions wiki!

# ### 226. Invert Binary Tree
### class Solution {
###     public TreeNode invertTree(TreeNode root) {
###         invert(root);
###         return root;
###     }
###     private void invert(TreeNode node){
###         if(node == null) return;
###         TreeNode temp = node.left;
###         node.left = node.right;
###         node.right = temp;
###         
###         if(node.left != null){
###             invert(node.left);
###         }
###         if(node.right != null){
###             invert(node.right);
###         }
###     }
### }

### class Solution {
###     public TreeNode invertTree(TreeNode root) {
###         if(root == null) return null;
###         LinkedList<TreeNode> queue = new LinkedList<>();
###         queue.add(root);
###         while(!queue.isEmpty()){
###             TreeNode t = queue.poll();
###             if(t.left != null){
###                 queue.add(t.left);
###             }
###             if(t.right != null){
###                 queue.add(t.right);
###             }
###             TreeNode temp = t.left;
###             t.left = t.right;
###             t.right = temp;
###         }
###         return root;
###     }
### }