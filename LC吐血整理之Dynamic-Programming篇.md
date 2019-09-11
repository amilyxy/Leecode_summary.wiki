### 70.爬楼梯
讲一下最容易理解的两个方法（以n = 5为例）：  
**1.暴力穷举法：** 每一步都有两种走法，直接穷举处所有走法，不符合要求的删除 
<div align=center><img src="https://upload-images.jianshu.io/upload_images/2939241-3d55ff0348d07154.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300"/  alt="符合要求的分支+1" ></div>    
关键函数：
  
```Python
def climb_stairs(i, n):
　　if i > n:
　　　　return 0
　　if i == n:
　　　　return 1
　　return climb_stairs(i+1, n)+climb_stairs[i+1]
```

**2. 动态规划法:** 到达第 ii 阶的方法总数就是到第 (i-1)(i−1) 阶和第 (i-2)(i−2) 阶的方法数之和  
关键函数：`ct[i] = ct[i-1] + ct[i-2]`　(climb_stairs[i] 表示到达i阶的方法数)  
　　　　　上述ct[i]实际上也是第i个斐波那契数  

### 62. 不同路径
很经典的题目，以前在排列组合里面好像做到过，不过动态规划和70题类似，只不过把一维换成了二维来思考，emmm说不定明天就变成三维了。    
今天好像没啥好说的，希望明天的动态规划能做出来吧  
