## **📝 Mad Libs Generator (Python)**



An interactive command-line Mad Libs game built using Python. This program reads a story template, detects placeholders, and prompts users to fill in words to create a fun and customized story.



#### **🚀 Features**

* Reads story from a text file
* Automatically detects placeholders (e.g., <noun>, <verb>)
* Uses sets to avoid duplicate inputs
* Replaces placeholders dynamically
* Interactive CLI experience



#### **How It Works**



The program reads a story from a file (story.txt)

It scans for placeholders enclosed in < >

Extracts unique placeholders using a set

Prompts the user to input words

Replaces placeholders with user inputs

Displays the final generated story



#### **🧩 Code Breakdown**

🔹 1. Reading the Story File

with open("story.txt", "r", encoding="utf-8") as f:

&#x20;   story = f.read()

Opens and reads the story template from a file

Stores content as a string

🔹 2. Extracting Placeholders

words = set()

Uses a set to store unique placeholders

Avoids asking the same input multiple times

🔹 3. Detecting Words Between < >

for i, char in enumerate(story):

Iterates through each character

Finds start < and end >

Extracts placeholder words

🔹 4. Taking User Input

answers\[word] = answer

Stores user responses in a dictionary

Maps placeholders → user inputs

🔹 5. Replacing Placeholders

story = story.replace(word, answers\[word])

Replaces all placeholders with user-provided words

Generates final story



#### **📂 File**

Main file:

Required file: story.txt (story template)

🛠️ How to Run

python Madlibs\_generator.py



*Make sure you have a story.txt file in the same directory.*



#### **Concepts Used**

* File handling
* String manipulation
* Loops \& conditionals
* Sets (unique values)
* Dictionaries (mapping inputs)
* CLI user interaction

