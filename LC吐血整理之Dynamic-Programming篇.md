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
　　return climb_stairs(i+1, n)+climb_stairs(i+1)
```

**2. 动态规划法:** 到达第 ii 阶的方法总数就是到第(i-1)阶和第(i-2)阶的方法数之和  
关键函数：`ct[i] = ct[i-1] + ct[i-2]`　(climb_stairs[i] 表示到达i阶的方法数)  
　　　　　上述ct[i]实际上也是第i个斐波那契数  

### 62&63. 不同路径 I&II  
**不同路径 I:**   是一个很经典排列组合题目，不过动态规划方法和70题类似，把一维换成了二维来思考，emmm说不定明天就变成三维了。      
**不同路径 II:**   这个题目想通了也不算难，重点在第一行第一列的一个初始化和`obstacleGrid[i][j] == 1`时的处理，话不多说看具体代码吧。  
