import random
import time

print("=" * 55)
print("        ADVANCED AI STUDY BUDDY AGENT")
print("=" * 55)

name = input("Enter your name: ")

print(f"\nWelcome, {name}!")
time.sleep(1)

questions = {
    "Science": {
        "Easy": [
            ("What planet is known as the Red Planet?", "mars"),
            ("What is H2O commonly called?", "water")
        ],
        "Medium": [
            ("What gas do plants absorb?", "carbon dioxide"),
            ("What force pulls objects towards Earth?", "gravity")
        ],
        "Hard": [
            ("What is the chemical symbol for Sodium?", "na"),
            ("What part of the cell contains DNA?", "nucleus")
        ]
    },

    "Math": {
        "Easy": [
            ("What is 12 x 8?", "96"),
            ("What is 15 + 27?", "42")
        ],
        "Medium": [
            ("What is the square root of 144?", "12"),
            ("What is 25% of 200?", "50")
        ],
        "Hard": [
            ("Solve: 3x = 27, x = ?", "9"),
            ("What is the value of pi rounded to 2 decimals?", "3.14")
        ]
    },

    "English": {
        "Easy": [
            ("Opposite of hot?", "cold"),
            ("Synonym of happy?", "joyful")
        ],
        "Medium": [
            ("What punctuation ends a question?", "question mark"),
            ("Past tense of go?", "went")
        ],
        "Hard": [
            ("What is a word that imitates a sound called?", "onomatopoeia"),
            ("What is the collective noun for lions?", "pride")
        ]
    }
}

score = 0
attempts = 0
history = []

quotes = [
    "Success is the sum of small efforts repeated daily.",
    "Learning never exhausts the mind.",
    "Every expert was once a beginner.",
    "Knowledge is power.",
    "Keep growing and keep learning."
]

while True:

    print("\n" + "=" * 40)
    print("1. Science")
    print("2. Math")
    print("3. English")
    print("4. Performance Report")
    print("5. Exit")
    print("=" * 40)

    choice = input("Choose an option: ")

    if choice == "5":
        break

    elif choice == "4":

        if attempts == 0:
            print("No questions attempted yet.")
            continue

        percentage = (score / attempts) * 100

        print("\n===== PERFORMANCE REPORT =====")
        print("Student:", name)
        print("Questions Attempted:", attempts)
        print("Correct Answers:", score)
        print("Percentage:", round(percentage, 2), "%")

        if percentage >= 90:
            grade = "A+"
        elif percentage >= 75:
            grade = "A"
        elif percentage >= 60:
            grade = "B"
        elif percentage >= 40:
            grade = "C"
        else:
            grade = "Needs Improvement"

        print("Grade:", grade)

        if percentage >= 80:
            print("AI Suggestion: Excellent work! Keep challenging yourself.")
        elif percentage >= 60:
            print("AI Suggestion: Good progress. Practice daily.")
        else:
            print("AI Suggestion: Spend more time revising basics.")

        continue

    if choice == "1":
        subject = "Science"
    elif choice == "2":
        subject = "Math"
    elif choice == "3":
        subject = "English"
    else:
        print("Invalid option.")
        continue

    print("\nDifficulty Levels")
    print("1. Easy")
    print("2. Medium")
    print("3. Hard")

    diff_choice = input("Choose difficulty: ")

    if diff_choice == "1":
        difficulty = "Easy"
    elif diff_choice == "2":
        difficulty = "Medium"
    elif diff_choice == "3":
        difficulty = "Hard"
    else:
        print("Invalid difficulty.")
        continue

    question, answer = random.choice(
        questions[subject][difficulty]
    )

    print("\nSubject:", subject)
    print("Difficulty:", difficulty)
    print("Question:", question)

    user_answer = input("Your answer: ").lower().strip()

    attempts += 1

    if user_answer == answer:
        print("Correct!")
        score += 1
        history.append("Correct")
    else:
        print("Incorrect!")
        print("Correct Answer:", answer)
        history.append("Wrong")

    print("Current Score:", score)
    print(random.choice(quotes))

print("\n" + "=" * 55)
print("FINAL REPORT")
print("=" * 55)

if attempts > 0:
    percentage = (score / attempts) * 100
else:
    percentage = 0

print("Student Name:", name)
print("Questions Attempted:", attempts)
print("Correct Answers:", score)
print("Percentage:", round(percentage, 2), "%")

if percentage >= 90:
    print("Final Grade: A+")
elif percentage >= 75:
    print("Final Grade: A")
elif percentage >= 60:
    print("Final Grade: B")
elif percentage >= 40:
    print("Final Grade: C")
else:
    print("Final Grade: Needs Improvement")

print("\nThank you for using Advanced AI Study Buddy Agent!")
