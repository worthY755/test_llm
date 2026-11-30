#библиотеки
import os
import langchain
#from openai import OpenAI
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

print(langchain.__version__)
#api-ключ
load_dotenv()

#рабочая зона

url = "https://api.deepseek.com"

client = OpenAI(
    base_url= url,
    api_key= os.environ["DEEP_SEEK_KEY"] 
)

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[{"role": "user", "content": "Расскажи что такое harness в llm"}]
)

print(response.choices[0].message.content)