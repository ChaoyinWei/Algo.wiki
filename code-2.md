1. 输入一个链表，输出该链表中倒数第k个结点。
```python
# -*- coding:utf-8 -*-
# class ListNode:
#     def __init__(self, x):
#         self.val = x
#         self.next = None

class Solution:
    def FindKthToTail(self, head, k):
        # write code here
        tmp = 1
        tmp_node = head
        if (not head):
            return;
        if (k==0):
            return 
        for i in range(k-1):
            if(tmp_node.next):
                tmp_node = tmp_node.next
            else:
                return 
        res = head
        while(tmp_node.next):
            res = res.next
            tmp_node = tmp_node.next
        return res
```
2. 输入两棵二叉树A，B，判断B是不是A的子结构。（ps：我们约定空树不是任意一个树的子结构）
```python
# -*- coding:utf-8 -*-
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None
class Solution:
    def HasSubtree(self, pRoot1, pRoot2):
        # write code here
        if not pRoot1 or not pRoot2:
            return False
        result = False
        if (pRoot1.val == pRoot2.val):
            result = self.DoseTree1HasTree2(pRoot1,pRoot2)
        if not result:
            return self.HasSubtree(pRoot1.left,pRoot2) or self.HasSubtree(pRoot1.right,pRoot2)
        return result
    def DoseTree1HasTree2(self, pRoot1, pRoot2):
        if not pRoot2:
            return True
        if not pRoot1:
            return False
        if pRoot1.val!=pRoot2.val:
            return False
        return self.DoseTree1HasTree2(pRoot1.left,pRoot2.left) and self.DoseTree1HasTree2(pRoot1.right,pRoot2.right)
```
3. 输入两个整数序列，第一个序列表示栈的压入顺序，请判断第二个序列是否可能为该栈的弹出顺序。假设压入栈的所有数字均不相等。例如序列1,2,3,4,5是某栈的压入顺序，序列4,5,3,2,1是该压栈序列对应的一个弹出序列，但4,3,5,1,2就不可能是该压栈序列的弹出序列。（注意：这两个序列的长度是相等的）hint:建立辅助栈
```python
# -*- coding:utf-8 -*-
class Solution:
    def IsPopOrder(self, pushV, popV):
        # write code here
        if len(pushV)!=len(popV) or len(pushV)==0:
            return False
        stack_push= []
        pt =0
        pt2 = 0
        while len(pushV)>0 and pt<len(pushV):
            stack_push.append(pushV[pt])
            pt+=1
            while len(stack_push)>0 and len(popV)>0 and popV[pt2]==stack_push[-1]:
                stack_push.pop()
                pt2+=1
        if len(stack_push)==0:
            return True
        else:
            return False
```
4. 输入一个整数数组，判断该数组是不是某二叉搜索树的后序遍历的结果。如果是则输出Yes,否则输出No。假设输入的数组的任意两个数字都互不相同。
```python
# -*- coding:utf-8 -*-
class Solution:
    def __init__(self):
        self.flag = True
    def VerifySquenceOfBST(self, sequence):
        # write code here
        if len(sequence)==0 and self.flag==True:
            return False
        else:
            self.flag = False
        if len(sequence)<=1:
            return True
        root = sequence[-1]
        idx =0
        while(sequence[idx]<root and idx<len(sequence)-1):
            idx+=1
        for i in range(idx,len(sequence)-1):
            if sequence[i]<root:
                return False
        return self.VerifySquenceOfBST(sequence[:idx]) and self.VerifySquenceOfBST(sequence[idx:-1])
```