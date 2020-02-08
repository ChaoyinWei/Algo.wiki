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