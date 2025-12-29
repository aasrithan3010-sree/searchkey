# searchkey
class Solution:     def searchkey(self,head,key):         temp=head         while temp!=None:             if temp.data==key:                 return True         temp=temp.next         return False
