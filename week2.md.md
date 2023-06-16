``` py
import numpy as np

def tsp_nearest_neighbor(dist_matrix):
    num_cities = len(dist_matrix)
    path = [0]  # 起始城市设为0
    visited = set([0])  # 已访问的城市

    current_city = 0  # 当前所在的城市

    while len(path) < num_cities:
        min_dist = np.inf
        nearest_city = None

        # 找到距离当前城市最近的未访问城市
        for next_city in range(num_cities):
            if next_city not in visited and dist_matrix[current_city][next_city] < min_dist:
                min_dist = dist_matrix[current_city][next_city]
                nearest_city = next_city

        # 更新路径和已访问集合
        path.append(nearest_city)
        visited.add(nearest_city)

        # 更新当前城市
        current_city = nearest_city

    # 添加回到起始城市的路径
    path.append(0)

    return path

# 测试数据，代表各城市之间的距离
distances = np.array([
    [0, 10, 15, 20],
    [10, 0, 35, 25],
    [15, 35, 0, 30],
    [20, 25, 30, 0]
])

# 调用函数获取最短路径
shortest_path = tsp_nearest_neighbor(distances)

print("最短路径:", shortest_path)

```
<br>references : ChatGPT