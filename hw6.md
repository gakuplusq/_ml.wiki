# 習題6
## 請為 micrograd 的 Value 類別加上下列函數
* [**CODE**](https://github.com/gakuplusq/_ml/blob/main/hw6.py)
* **輸出範例**
```py
x = Value(2.0)

# Sigmoid
s = x.sigmoid()
s.backward()
print(f"Sigmoid(2.0) = {s.data}, ∂s/∂x = {x.grad}")

# Reset gradient
x.grad = 0

# Exp
e = x.exp()
e.backward()
print(f"exp(2.0) = {e.data}, ∂exp/∂x = {x.grad}")

```