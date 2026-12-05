# Mean-of-Array-after-Removing-Some-Elements
class Solution:
    def trimMean(self, arr: list[int]) -> float:
        r=sorted(arr)
        n=len(r)
        a=n//20
        res=[]
        for i in range(a,n-a):
            res.append(r[i])
        r1=float(sum(res)/len(res))
        return r1
