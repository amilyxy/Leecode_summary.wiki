### 144. 二叉树的前序遍历  
二叉树是每个结点最多有两个子树的树结构,是一种非线性结构  
刚开始写了一个小时自以为的前序遍历，好不容易能执行代码，结果提交不通过（图源水印） 
  
![记清楚](https://upload-images.jianshu.io/upload_images/2939241-61bf125df187bf96.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/610)
  
今日**Tips: 二叉树的遍历**   
　　树的遍历实质上是将二叉树的各个结点转换成为一个线性序列来表示，按照根节点访问的顺序不同，分为以下三种：前序遍历，中序遍历，后序遍历。  
**前序遍历 preOrder**：  
　　对树中的任意节点来说，访问顺序：本节点->左子树->右子树。  
　　`递推公式: preOrder(r) = print r->preOrder(r->left)->preOrder(r->right)`  
**中序遍历 inOrder**：  
　　对于树中的任意节点来说，访问顺序：左子树->本节点->右子树。    
　　`递推公式: inOrder(r) = inOrder(r->left)->print r->inOrder(r->right)`  
**后序遍历 postOrder**：  
　　对于树中的任意节点来说，访问顺序：左子树->右子树->本节点。  
　　`递推公式: postOrder(r) = postOrder(r->left)->postOrder(r->right)->print r`  
  
[一篇文章学会二叉树和二叉查找树](https://zhuanlan.zhihu.com/p/65663234)  
  
### 94&145-中序遍历&后序遍历  
之所以放在一起写呢，是因为二叉树的前中后序遍历“换汤不换药”  
`Tree.py`里面的方法三不错，方法二是一次性堆进去，然后取出来，方法三即取即用。  