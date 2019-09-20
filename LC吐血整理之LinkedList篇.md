### 206.反转链表  
看到一个很有意思的答案  
```Python
class Solution:
    def reverseList(self, head):
        p, rev = head, None
        while p:
            rev, rev.next, p = p, rev, p.next
        return rev
```
**Tips1:** Python的连续赋值   
python中可以使用连续赋值的方式来一次为多个变量进行赋值的
```Python
>>> x=y=z=1 等价于 x, y, z = 1, 1, 1
# 需注意 如果赋值为列表或者字典
>>> x=y=z=[1,2,3]
>>> a[1] = 4   # x,y,z 都是指向列表的指针 
b = [1,4,3]
```
**Tips2:**  Python的多元赋值     
python的多元赋值原理： tuple的元组封装和序列拆封
```Python
>>> t = ‘hello’, ‘amilyxy’, ‘bye’  # 元组封装 (‘hello’, ‘amilyxy’, ‘bye’) 
>>> x, y, z = t     # 序列拆封   要求左侧变量数目与序列元素数目相等
x:'hello' y:'amilyxy' z:'bye'
# 多元赋值变量交换：先将等号右边进行元组封装
>>> x,y,z = z,x,y   # x,y,z = (x:'bye','hello','amilyxy')
x:'bye' y:'hello' z:'amilyxy'   
```
### 141.环形链表  
其实这个题目我是这样想的，给链表实例对象添加一个属性，记录是否被访问到了 ，但其实本质也是把链表破坏了，有点不太好==    
感觉双指针是比较好的解决方法,指针`slow`每次走一步，指针`fast`每次走两步，如果他们最终遇上了，就说明链表中有环  

### 24.两两交换链表中的节点    
我的迭代解决方案，看看就好，变量太多，不推荐  
<div align=center><img src="https://upload-images.jianshu.io/upload_images/2939241-eb6e7f890a5aebd7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/600"/  alt="我的迭代解决方案" ></div>   

- [编写递归函数的思路和技巧](https://zhuanlan.zhihu.com/p/34287414)   

- [python的尾递归优化](https://www.cnblogs.com/Alexander-Lee/archive/2010/09/16/1827587.html)  



