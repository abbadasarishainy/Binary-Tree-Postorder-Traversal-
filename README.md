# Binary-Tree-Postorder-Traversal
Binary Tree Postorder Traversal 
class Solution(object):
    def postorderTraversal(self, root):
        result = []
        stack = []
        if root:
            stack.append(root)
        while stack:
            node = stack.pop()
            result.append(node.val)
            if node.left:
                stack.append(node.left)
            if node.right:
                stack.append(node.right)
        result.reverse()
        return result