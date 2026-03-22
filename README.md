# New-gpt-ai-
Mithun
# Clone your repo locally (replace <username> with your GitHub username)
git clone https://github.com/<username>/TinyBotAI.git

# Move into your repo folder
cd TinyBotAI

# Create your TinyBot AI Python file
echo "import openai
import os

openai.api_key = os.environ.get('OPENAI_API_KEY')

print('Hey bro 😎! I am your smart TinyBot. Type exit to quit.')

while True:
    user_input = input('You: ')
    if user_input.lower() == 'exit':
        print('Chatbot: Bye bro 😎! Catch you later.')
        break
    response = openai.Completion.create(
        model='text-davinci-003',
        prompt=f'Chat with a fun, friendly assistant: {user_input}',
        temperature=0.7,
        max_tokens=150
    )
    answer = response.choices[0].text.strip()
    print(f'Chatbot: {answer}')" > tinybot.py

# Stage the file for commit
git add tinybot.py

# Commit the file
git commit -m "Add TinyBot AI GPT chatbot"

# Push to GitHub
git push origin main
