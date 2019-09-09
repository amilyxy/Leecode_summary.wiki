### 78. 子集  
今天的收获很大，知道了我不适合做算法 :)  
　　刚开始用最原始的方法，感觉会写的很复杂，然后看分类Backtracking，突然想到是不是可以用回溯，然后我折腾了快两个小时 :)，最后还是差一点，尽管很绝望，能学到的东西还是蛮多的...  
　　我最难理解的是回溯算法，所以还是在这里详细的解释一下。其中回溯算法可以以 **深度优先遍历** 和 **宽度优先遍历**为基础，详情见右下图(都是神仙方法啊)：  
 　　看了很久，跟树结合很巧妙，在搜索过程可根据约束条件剪枝（避免不必要的搜素）    
<div align=center><img src="https://upload-images.jianshu.io/upload_images/2939241-68f06f44e821b7e4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/500"/  alt="回溯算法（深度优先遍历）" ></div>  
<div align=center><img src="https://upload-images.jianshu.io/upload_images/2939241-63f2f98ff3ee4864.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300"/  alt="想象成一棵树，类似树的遍历" ></div>
 
### 90.子集II   
既然题目要求不能有重复的子集，就要从两个方面着手：  
**1. 找出所有子集->筛选**    
**2. 找子集的过程中主动避免重复**  
　　我就只会做最笨的方法咯，但肯定是有比较trick的方法...（多看多想，总结一下），比如[统计频数法](https://leetcode-cn.com/problems/subsets-ii/solution/tong-ji-pin-ci-zai-zu-he-fa-by-mai-mai-mai-mai-zi/)，又比如[数组排序再组合](https://leetcode-cn.com/problems/subsets-ii/solution/zai-zi-ji-de-ji-chu-shang-zeng-jia-qu-zhong-python/)   
今日份的**Tips:**  list的相等问题：  
```Python  
>>> list1 = [1, 2, 3, 4]  list2 = [1, 2, 3, 4]  list3 = [4, 3, 2, 1]
>>> list1 == list2        #  判断严格相等 (元素及顺序相等)
True
>>> list1 == list3       
False
>>> sorted(list1) == sorted(list3)     # 只要求元素相等  
>>>list1.sort() == list3.sort()     #sorted()生成新的数组/list.sort()对自身改变
```
### 77. 组合  
　　这个题目就是子集的子集？？，还是“换汤不换药”，遍历会了什么都好做，只不过是往上加点条件罢了..不过多撰述了..  
