### 28.实现strStr()  
知识点：数组的切片  
题外话：真是个呆子，我有毒，刚开始一直想着用双指针去做（Array后遗症）  
 　 　　（❓传说中的暴力匹配法）  
大神吐槽：这个题本意是KMP！！不是用内置函数解决（原谅我KMP都不知道是什么）  

**简单版(菜鸡版)：**  
```Python
# 几种字符匹配的方法
>>> string = "hello, this is string example....wow!!!"
>>> string.find/index("exam")      # method 1
22
>>> import re   # re模块中好像有很多关于字符匹配/替换的函数
>>> re.search("exam",string)
<_sre.SRE_Match object; span=(22, 26), match='exam'>
```
**高手版：** KMP-Knuth-Morris-Pratt-字符串匹配算法  
1 [阮一峰大佬-字符串匹配的KMP算法](http://www.ruanyifeng.com/blog/2013/05/Knuth%E2%80%93Morris%E2%80%93Pratt_algorithm.html)  
0 [从头到尾彻底理解KMP](https://blog.csdn.net/v_july_v/article/details/7041827)   
！！敲重点，下面这个有时间请务必看完并熟知  
### 14.最长公共前缀  
我太难了，官方题解方法好复杂，不想看了,还是评论区看得过眼~  
**zip():**   
　将可迭代的对象作为参数，将对象中对应的元素打包成元组，返回由这些元组组成的列表 (python3返回对象)。  
　如果各个迭代器的元素个数不一致，则返回列表长度与最短的对象相同，利用 * 号操作符，可以将元组解压为列表。  
```Python
>>> a = [1,2,3]，b = [4,5,6,7,8]
>>> zipped = zip(a, b)   list(zipped)
[(1, 4), (2, 5), (3, 6)]         # py3需要list()转换 或者 *
>>> zip(*zipped)                 # 与 zip 相反，*zipped 可理解为解压，返回二维矩阵式
[(1, 2, 3), (4, 5, 6)]
>>> nums = ['flower','flow','flight']
>>> for i in zip(*num):
>>>     print(i)
('f', 'f', 'f')
('l', 'l', 'l')
('o', 'o', 'i')
('w', 'w', 'g')
```
### 58.最后一个单词的长度    
得改: 遇到`if`很多的代码就总觉得这样的代码不好，不想写，总而言之：**跑通的是爸爸**   
**split():**    
　　指定分隔符对字符串进行切片, para: num(分割为num+1个字符串)    
**strip([chars]):**    
　　移除字符串头尾指定的字符序列  rstrip(): 删除末尾的指定字符 lstrip()开头  
```Python  
# split() 和 split(' ')的区别  
>>> strs = " a b c  d  "
>>> strs.split()
['a', 'b', 'c', 'd']
# split(): 多个空格当成一个空格；split(' '): 多个空格也要分割，分割为空。
>>> strs.split(' ')      
['', 'a', 'b', 'c', '', 'd', '', '']        # 真的是乱七八糟的
```
---
@amilyxy 


