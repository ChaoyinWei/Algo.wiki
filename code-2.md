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