### 389.找不同   
篇名是位操作，但我好像并没有这么做    
今日份**Tips-1:**python中`list`转`str`    
　　难道只有我一个人以为可以`str(list)`直接转换吗哈哈哈???      
```Python  
# "".join(list)
>>> a = ["a", "m", "i", "l", "y", "x", "y"]
>>> "".join(a)
'amilyxy'
``` 
今日份**Tips-2:** 字符与ASCII转换    
`ord()` 求字符的ASCII码  
`chr()` 求ASCII对应的字符  
今日份**Tips-3:** 字符串中字符的删除  
　　string **没有remove方法**，之前在String篇有介绍过`strip()` `lstrip()` `rstrip()`,但这些只针对收尾操作，不灵活，要删除中间字符可用 `str.replace('s', '')`。    
### 136. 只出现一次的数字    
我是真的第一次知道异或有交换律定理 /狗头  

