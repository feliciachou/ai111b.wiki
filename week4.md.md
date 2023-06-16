```py 
import openai

# 设置OpenAI API凭证
openai.api_key = 'YOUR_API_KEY'

def generate_text(prompt):
    response = openai.Completion.create(
        engine='text-davinci-003',  # 使用GPT-3.5模型
        prompt=prompt,
        max_tokens=100,  # 生成的最大长度（可根据需要调整）
        temperature=0.7,  # 控制生成文本的多样性（可根据需要调整）
        n=1,  # 生成一个样本
        stop=None,  # 可以添加停止词以控制生成文本的结束（可选）
    )

    generated_text = response.choices[0].text.strip()
    return generated_text

# 提示信息
prompt = "Once upon a time"

# 调用API生成文本
generated_text = generate_text(prompt)

print("生成的文本:")
print(generated_text)

```

<br>references : ChatGPT