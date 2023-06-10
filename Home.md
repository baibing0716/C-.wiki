Welcome to the C- wiki!
# 二叉树的执行顺序 traverse(root->left)之后会执行后序位置的code
```
        3
       /  \
      9    20
          /  \
         15   7
void traverse(BinaryTree* root)
{
    if (root == nullptr) {
        return;
    }
    // 前序位置
    traverse(root->left);
    // 中序位置
    traverse(root->right);
    // 后序位置
}
```
leetcode的区间问题
https://mp.weixin.qq.com/s/ioUlNa4ZToCrun3qb4y4Ow