# CodeAlpha Internship - Task 2
## AI FAQ Chatbot

### Project Description
This is a simple AI FAQ Chatbot developed using Python.
It answers frequently asked questions related to
Artificial Intelligence, Python and Machine Learning.

### Technologies Used
- Python
- Dictionary
- Conditional Statements
- While Loop
- String Handling

### Features
- Answers predefined questions.
- Handles unknown questions.
- Interactive chatbot interface.
- Exits when the user types "bye".

### How to Run

1. Install Python.
2. Download or clone this repository.
3. Open the project folder.
4. Run the following command:

```bash
python main.py
```

### Internship
CodeAlpha Python Programming Internship

### Task
Task 2 - AI FAQ Chatbot

### Submitted By
T. Anil Sai



## SOURCE CODE ##

print("===================================")
print("       FAQ CHATBOT")
print("===================================")

faqs = {
    "hello": "Hello! Welcome to our chatbot.",
    "hi": "Hi! How can I help you?",
    "what is ai": "AI stands for Artificial Intelligence.",
    "what is python": "Python is a popular programming language.",
    "what is machine learning": "Machine Learning is a branch of AI that allows computers to learn from data.",
    "what is your name": "I am an FAQ Chatbot.",
    "how are you": "I am fine! Thank you for asking.",
    "what is internship": "An internship provides practical work experience.",
    "who developed you": "I was developed using Python.",
    "bye": "Goodbye! Have a nice day."
}

print("\nWelcome! Ask me a question.")
print("Type 'exit' to stop the chatbot.\n")

while True:
    user_input = input("You: ").lower().strip()

    if user_input == "exit":
        print("Bot: Thank you for chatting. Goodbye!")
        break

    elif user_input in faqs:
        print("Bot:", faqs[user_input])

    else:
        print("Bot: Sorry, I don't know the answer. Please try another question.")
Show message actions



## OUTPUT ##

🤖 AI FAQ CHATBOT
Welcome! Ask me questions about AI and Python.
Type 'bye' to exit.

You: what is ai
Bot: AI stands for Artificial Intelligence. It makes computers perform tasks that normally require human intelligence.

You: what is machine learning
Bot: Machine Learning is a branch of AI that helps computers learn from data.

You: what is python
Bot: Python is a popular programming language used in AI, web development and data science.

You: what is chatbot
Bot: A chatbot is a computer program that communicates with users and answers their questions.

You: what is nlp
Bot: NLP stands for Natural Language Processing. It helps computers understand human language.

You: what is deep learning
Bot: Deep Learning is a part of Machine Learning that uses neural networks.

You: what is dataset
Bot: A dataset is a collection of information used to train and test machine learning models.

You: what is ai used for
Bot: AI is used in healthcare, education, banking, robotics and many other fields.

You: what is robotics
Bot: Sorry, I don't know that answer. Please ask another question.

You: bye
Bot: Thank you! Goodbye!

