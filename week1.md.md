``` py
import numpy as np

def linear_regression(x, y):
    n = len(x)
    x_mean = np.mean(x)
    y_mean = np.mean(y)

    # 計算回歸線的斜率 b 和截距 a
    numerator = np.sum((x - x_mean) * (y - y_mean))
    denominator = np.sum((x - x_mean) ** 2)
    b = numerator / denominator
    a = y_mean - b * x_mean

    return a, b

# 測試資料
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 3, 4, 5, 6])

# 呼叫函式進行線性回歸
a, b = linear_regression(x, y)

print("回歸方程式: y =", a, "+", b, "x")
```
<br>references : ChatGPT
