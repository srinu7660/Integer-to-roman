# Integer-to-roman
class Solution:     def intToRoman(self,n):         m=[(1000,"M"),(900,"CM"),(500,"D"),(400,"CD"),(100,"C"),(90,"XC"),(50,"L"),(40,"XL"),(10,"X"),(9,"IX"),(5,"V"),(4,"IV"),(1,"I")]         r=""         for v,s in m:             while n>=v:n-=v;r+=s         return r
