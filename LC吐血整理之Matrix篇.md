### 63.旋转图像
其实官方题解中转置加翻转是比较简洁的方法  
下图是题解方法二的图解（仅供参考：  
![我写的好像跟题解方法二类似](https://upload-images.jianshu.io/upload_images/2939241-413e74d2905c6252.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/600)  

今日份的**Tips1:**  `List.reverse()`
```Python
>>> matrix[i]= [1, 2, 3]
>>> matrix[i].reverse()
[3, 2, 1]
```
今日份的**Tips2:**   python中向上取整与向下取整
```Python
>>> import math
# n为整数 对n/2向上取整
>>> math.ceil(n/2) / (n // 2 + n % 2) / (n + 1) / 2
>>> math.floor(2.3)   # 向下取整
2
>>> round(2.3)    #四舍五入
2
>>> 
```