---  
所有题解方法请移步 [github-Leecode_summary](https://github.com/amilyxy/Leecode_summary)   
### 200. 岛屿数量  
 三个字：不会做，没有什么好的思路，虽然理解了题目的意思，但是真的没法用程序表达出来，也是一种绝望啊~   
话不多说，直接进入题解，讲一讲学到的知识吧:　[参考资料：Flood Fill](http://www.pianshen.com/article/172962944/)
**今日份重要的Tips:**  
以下针对的都是无向图，且图已经用邻接矩阵表示。  
#### DFS:  
- **概念理解**   
> DFS(Deep First Search) 深度优先搜索：是一种用于遍历或者搜索树和图的算法，属于盲目搜索。  
　　沿着树的深度遍历树的节点，尽可能深的搜索树的分支，如果没有节点可以搜索，将回溯到发现该节点的“源节点”，直到访问完从源节点可达到的所有节点。(递归下去，回溯上来)  
　　此刻若发现还有未访问的节点，则选择其中一个作为源节点并重复以上过程，整个进程反复进行直到所有节点都被访问为止。  
- **实现方法**   
类似于树的先序遍历  
使用堆栈结构-先进后出  
实例：寻找迷宫出口（不撞南墙不回头）,目标明确，就是为了找出口  
-  **算法思路** `python`    
递归实现 ⬇  
```Python
'''
假设graph大小为m*n   
graph[i][j]: 情况一：有值   比如 1:可访问单元  0：该单元不可访问 
             情况二：无值（所有单元均可访问，也就是迷宫没有障碍物）
marked[m][n]: 用于标记graph上哪些点走过
directions: 用于实现左上右下的移动
state(graph[i][j]) = S：graph[i][j]满足某种状态/条件S
'''
directions = [(-1, 0), (0, -1), (1, 0), (0, 1)]
def solution(graph):
    marked = [[0 for _ in range(m)] for ) in range(n)]     
    # 图不连通需要遍历整张图
    for i in range(m):
        for j in range(n):
            //相应dfs条件//
            dfs(graph, marked, i, j)
def dfs(graph, marked, i, j):
    marked[new_i][new_j] = 1
    if state(graph[i][j]) = S：
     // 相应处理
     # 接下来进行DFS搜索
    for direc in directions:
        new_i = i+direc[0]
        new_j = j+direc[1]
        if (0<=new_i<m) and (0<=new_j<n) and not marked[new_i][new_j] and graph[new_i][new_j] == 1：
            dfs(graph, marked, new_i, new_j)
            # marked[new_i][new_j] = 1 是否需要这一步视情况而定        
```
实际上递归非常消耗内存，如果graph过大，容易发生溢出，DFS也可用stack实现`queue.append()` `queue.pop()`先进后出，具体可参考BFS  
#### BFS:  
- **概念理解**
> BFS(Breath First Search) 广度优先搜索：搜索树和图的算法，也是一种盲目搜素。  
　　BFS从树的宽度遍历树的节点     
- **实现方法**  
类似树的层次遍历    
使用队列结构（先进先出）    
实例：寻找迷宫出口的最短路径 ，大范围搜索  
- **算法思路** `python` 
```
'''
假设graph大小为m*n   
graph[i][j]: 情况一：有值   比如 1:可访问单元  0：该单元不可访问   
             情况二：无值（所有单元均可访问，也就是迷宫没有障碍物）  
marked[m][n]: 用于标记graph上哪些点走过  
directions: 用于实现左上右下的移动  
state(graph[i][j]) = S：graph[i][j]满足某种状态/条件S  
'''
from collections import deque    # deque：双向队列
def bfs(graph, marked):
    marked = [[0 for _ in range(m)] for ) in range(n)]     
    # 如果图不连通，仅靠一次搜索无法遍历整张图，需要外循环（14-17可删）
    for i in range(m):
        for j in range(n):
            //相应 graph[i][j]条件//
            //相应处理//
            queue = deque()
            queue.append((i, j))    # 从队列右侧添加
            marked[i][j] = 1      #  进队列就标记已访问
            while queue:
                x, y = queue.popleft()
                if state(graph[i][j]) = S: 
                  //相关处理//
                for direc in directions:
                    new_x = x + direc[0]
                    new_y = y + direc[1]
                    if (0<=new_x<m) and (0<=new_y<n) and not marked[new_x][new_y] and graph[new_x][new_y] == 1：
                        queue.append((new_x, new_y))
                        marked[new_x][new_y] = 1      
```
#### IDDFS:  

#### 总结  
两种搜索方法都属于盲目搜索，都不是很难，理解之后就好好的做下面的题吧，不要看题解啦 !   

### 130.被围绕的区域  
不得不说，总结一下DFS和BFS还是挺有用的，今天做题很迅速 (假的，今天的亮点是用队列去存储 ‘X’2‘O’ 的单元格。  
**今日份的small Tips:**  关于deque基本操作，有机会再补充  
```Python  
# deque 为双向队列
from collections import deque
queue = deque()
# 在双向队列的右边/左边添加
queue.append() / queue.appendleft()
# 删除所有queue元素
queue.clear()
# 在双向队列的右边/左边删除并返回一个元素
queue.pop() / queue.popleft()
```




















