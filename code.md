1. 在一个二维数组中（每个一维数组的长度相同），每一行都按照从左到右递增的顺序排序，每一列都按照从上到下递增的顺序排序。请完成一个函数，输入这样的一个二维数组和一个整数，判断数组中是否含有该整数。
```python
# -*- coding:utf-8 -*-
class Solution:
    # array 二维列表
    def Find(self, target, array):
        # write code here
        m = len(array)
        n = len(array[0])
        start_i = m-1
        start_j = 0
        while start_i>=0 and start_j<=n-1:
            if array[start_i][start_j]>target:
                start_i-=1
            elif array[start_i][start_j]<target:
                start_j+=1
            else:
                return True
        return False
```
2. 