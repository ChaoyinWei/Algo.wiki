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
2. 输入某二叉树的前序遍历和中序遍历的结果，请重建出该二叉树。假设输入的前序遍历和中序遍历的结果中都不含重复的数字。例如输入前序遍历序列{1,2,4,7,3,5,6,8}和中序遍历序列{4,7,2,1,5,3,8,6}，则重建二叉树并返回。
```python
# -*- coding:utf-8 -*-
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None
class Solution:
    # 返回构造的TreeNode根节点
    def reConstructBinaryTree(self, pre, tin):
        # write code here
        if len(pre)==0 or len(tin)==0:
            return None
        root = TreeNode(pre[0])
        i = 0
        while i<len(pre) and tin[i]!=pre[0]:
            i+=1
        root.left = self.reConstructBinaryTree(pre[1:i+1], tin[:i])
        root.right = self.reConstructBinaryTree(pre[i+1:],tin[i+1:])
        return root
```
3. 把一个数组最开始的若干个元素搬到数组的末尾，我们称之为数组的旋转。
输入一个非递减排序的数组的一个旋转，输出旋转数组的最小元素。
例如数组{3,4,5,1,2}为{1,2,3,4,5}的一个旋转，该数组的最小值为1。
NOTE：给出的所有元素都大于0，若数组大小为0，请返回0。
```python
# -*- coding:utf-8 -*-
class Solution:
    def minNumberInRotateArray(self, rotateArray):
        # write code here
        left = 0
        right  = len(rotateArray)-1
        res = rotateArray[0]
        while(left+1<right):
            mid = (left+right)//2
            if rotateArray[mid]>rotateArray[left]:
                left = mid
            elif rotateArray[mid]<rotateArray[left]:
                right = mid
            else:
                left+=1
        res = min(rotateArray[left],rotateArray[right])
        return res
```
4. 一只青蛙一次可以跳上1级台阶，也可以跳上2级。求该青蛙跳上一个n级的台阶总共有多少种跳法（先后次序不同算不同的结果）。
```python
# -*- coding:utf-8 -*-
class Solution:
    def jumpFloor(self, number):
        # write code here
        if number<1:
            return 0
        if number==1:
            return 1
        a = 1
        b = 1
        for i in range(1,number):
            tmp = b
            b = a+b
            a = tmp
        return b
```
5. 一只青蛙一次可以跳上1级台阶，也可以跳上2级……它也可以跳上n级。求该青蛙跳上一个n级的台阶总共有多少种跳法。
```python
# -*- coding:utf-8 -*-
class Solution:
    def jumpFloorII(self, number):
        # write code here
        n = 1
        for i in range(1,number):
            n*=2
        return n
```
6.输入一个整数，输出该数二进制表示中1的个数。其中负数用补码表示。
```C++
class Solution {
public:
     int  NumberOf1(int n) {
         int count = 0;
         while(n){
             count++;
             n = n & (n-1);
         }
         return count;
     }
};
```
7. 给定一个double类型的浮点数base和int类型的整数exponent。求base的exponent次方。
保证base和exponent不同时为0
```C++
class Solution {
public:
    double Power(double base, int exponent) {
        if(exponent==1){
            return base;
        }
        if(exponent==0){
            return 1;
        }
        double result = 0;
        if (exponent<0){
            result = unsignPower(base, -exponent);
        }
        else{
            result = unsignPower(base, exponent);
        }
        if(exponent<0){
            return 1./result;
        }
        return result;
    }
    double unsignPower(double base, unsigned int exponent){
        if(exponent==1){
            return base;
        }
        if (exponent==0){
            return 1;
        }
        if (base==0){
            return 0;
        }
        double res = unsignPower(base,exponent>>1);
        res *= res;
        if (exponent & (0x1)){
            res *= base;
        }
        return res;
    }
};
```