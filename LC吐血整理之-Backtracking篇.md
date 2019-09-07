### 78. 子集  
今天的收获很大，知道了我不适合做算法 :)  
　　刚开始用最原始的方法，感觉会写的很复杂，然后看分类Backtracking，突然想到是不是可以用回溯，然后我折腾了快两个小时 :)，最后还是差一点，尽管很绝望，能学到的东西还是蛮多的...  
　　我最难理解的是回溯算法，所以还是在这里详细的解释一下，这个题目中回溯算法是以 **深度优先遍历** 为基础的。
<div align=center><img src="https://upload-images.jianshu.io/upload_images/2939241-68f06f44e821b7e4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/500"/  alt="回溯算法" ></div>  
<div align=center><img src="https://upload-images.jianshu.io/upload_images/2939241-63f2f98ff3ee4864.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300"/  alt="想象成一棵树，类似树的遍历" ></div>   
  
### 90.子集II  
今日份的**Tips:** list的相等问题：  
```Python
>>> list1 = [1, 2, 3, 4]  list2 = [1, 2, 3, 4]  list3 = [4, 3, 2, 1]
>>> list1 == list2        #  判断严格相等 (元素及顺序相等)
True
>>> list1 == list3       
False
>>> sorted(list1) == sorted(list3)     # 只要求元素相等  
>>>list1.sort() == list3.sort()     #sorted()生成新的数组/list.sort()对自身改变
```  








