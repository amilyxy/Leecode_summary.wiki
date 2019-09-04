### 1. 两数之和  
　　hash() 用于获取取一个对象（字符串或者数值等）的哈希值  
> 散列表(Hash table，也叫哈希表)，是根据关键码值(Key value)而直接进行访问的数据结构。  
　　它通过把关键码值(Key)映射到表中一个位置来访问记录，以加快查找的速度，这个映射函数叫做散列函数f(Key)，存放记录的表叫做散列表(M)。 
 给定表M。  

第一题的题解方法用dict模拟hash：  
```Python
class Solution(object):
        hashmap = {}
        for ind,num in enumerate(nums):
            hashmap[num] = ind            # num不唯一会覆盖  因为题目声明存在唯一解 so who care
        for i,num in enumerate(nums):
            j = hashmap.get(target - num)      # 根据key获取value: dict.get(key)/dict[key]
            if j is not None and i!=j:
                return [i,j]    
```
```Python
# 附： 根据dict的value获取对应的key
def get_keys(d, value):
    return [k for k,v in d.items() if v == value]     #value 可以不唯一
```
### 27. 移除元素  
**List.pop(）/ dict.pop()**   
　　删除元素，会把后面的元素往前移。在数组剔除操作中，如果采用正循环，会打乱原有的数组顺序，**建议考虑逆循环**  
**list.remove()**  
　　删除列表中首次出现的指定元素，不存在该元素则**抛出异常**  
**filter()**  
　　`filter(lambda x: x != val, nums)`   
### 26. 删除排序数组中的重复项  
出现了一个重要的问题　**不认真审题**，题目强调是 **排序数组** 和 **不使用额外的数组空间** 所以做题之前还是要有效率的看题 ==  
数组操作型可以考虑 **双指针** !!  
**set(list)**:  
　　返回的是一个**无序**和**不重复**序列  
###  80.删除排序数组中的重复项 II    
突然觉得想法还是很重要的，像我就只会用最原始最笨重的方法，看了题解之后竟然觉得有点神奇？？？（请叫我菜鸡）   
　　比如这个题，其实可以拓展到保留k个重复元素，尽量写出来的代码变换需求之后不需要重新写~~  
```Python
# range盘点
>>> range(1, 10, 2)
[ 1, 3, 5, 7, 9]
>>> range(0, 10, -1)
[0, -1, -2, -3, -4, -5, -6, -7, -8, -9]
>>> range(5, -1, -1)
[5, 4, 3, 2, 1, 0]
>>> range(5, 1, -1)
[5, 4, 3, 2]
```
```Python
# list索引问题  
>>> nums = [0, 1, 2, 3, 4, 5, 6]
>>> nums[-1] 
5
>>> nums[-2:]
[ 5, 6]
>>> range(: -3)
[0, 1, 2, 3]
```
---
@amilyxy  
2019.8.27 感觉一个题目做好久啊~~ 坚持！！！！  
