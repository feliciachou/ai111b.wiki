# 《狼、羊、甘藍菜》過河的問題
``` py
def is_valid(state):
    # 检查状态是否合法
    if state[1] == state[2] and state[0] != state[1]:
        return False
    if state[2] == state[3] and state[0] != state[2]:
        return False
    return True

def dfs(state, path):
    if len(path) == 8:
        return path

    for i in range(4):
        if state[i] == state[0]:
            # 人和物品在一起，可以尝试所有组合
            for j in range(4):
                if state[j] == state[0]:
                    continue
                new_state = state[:]
                new_state[0] = 1 - state[0]
                new_state[i] = 1 - state[i]
                new_state[j] = 1 - state[j]

                if is_valid(new_state):
                    path.append((i, j))
                    result = dfs(new_state, path)
                    if result is not None:
                        return result
                    path.pop()

    return None

# 初始化状态为[0, 0, 0, 0]，表示人、狼、羊和甘蓝菜的位置都在起始岸边
initial_state = [0, 0, 0, 0]
initial_path = []

# 调用DFS算法查找最佳顺序
solution = dfs(initial_state, initial_path)

# 打印结果
actions = ["人", "狼", "羊", "甘蓝菜"]
for step in solution:
    left = actions[step[0]]
    right = actions[step[1]]
    print("带着{}和{}过河".format(left, right))
```
<br>references : ChatGPT