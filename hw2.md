# 習題2 
## 請用爬山演算法求解旅行推銷員問題 
* [**CODE**](https://github.com/gakuplusq/_ml/blob/main/hw2.py)
```py 
def distance(p1, p2):
    x1, y1 = p1
    x2, y2 = p2
    return ((x2-x1)**2+(y2-y1)**2)**0.5
```
這是 **歐幾里得距離公式**，計算兩城市之間的距離。
```py
def height(p):
    dist = 0
    plen = len(p)
    for i in range(plen):
        dist += distance(citys[p[i]], citys[p[(i+1)%plen]])
    return -dist
```
為了使用「爬山演算法最大化高度」，把距離取負數。
**距離越小，高度（-距離）就越大 → 越好**

