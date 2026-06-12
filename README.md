# AI Study Buddy Agent
# Holiday Homework Project in Python

import random
import time

print("===================================")
print("      AI STUDY BUDDY AGENT")
print("===================================")

name = input("Enter your name: ")

print("\nHello,", name + "!")
time.sleep(1)

subjects = {
    "science": [
        ("What planet is known as the Red Planet?", "mars"),
        ("What gas do plants absorb?", "carbon dioxide"),
        ("What is H2O commonly called?", "water")
    ],

    "math": [
        ("What is 12 x 8?", "96"),
        ("What is the square root of 81?", "9"),
        ("What is 15 + 27?", "42")
    ],

    "english": [
        ("What is the synonym of 'happy'?", "joyful"),
        ("What is the opposite of 'hot'?", "cold"),
        ("Which punctuation mark ends a question?", "question mark")
    ]
}

score = 0

while True:

    print("\nChoose a subject:")
    print("1. Science")
    print("2. Math")
    print("3. English")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        subject = "science"

    elif choice == "2":
        subject = "math"

    elif choice == "3":
        subject = "english"

    elif choice == "4":
        print("\nFinal Score:", score)
        print("Goodbye,", name + "!")
        break

    else:
        print("Invalid choice! Try again.")
        continue

    question, answer = random.choice(subjects[subject])

    print("\nQuestion:")
    print(question)

    user_answer = input("Your answer: ").lower()

    if user_answer == answer:
        print("Correct!")
        score += 1

    else:
        print("Wrong!")
        print("Correct answer is:", answer)

    print("Current Score:", score)

    motivational_quotes = [
        "Keep going, future genius",
        "Your brain is leveling up",
        "Tiny progress still counts",
        "Studying today = flexing tomorrow"
    ]

    print(random.choice(motivational_quotes))
    # AI Study Buddy Agent

This is a Python-based AI educational assistant project.

Features:
- Quiz system
- Multiple subjects
- Score tracking
- Motivational responses

Created using Python.
