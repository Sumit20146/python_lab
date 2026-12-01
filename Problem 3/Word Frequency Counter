import re

with open("input.txt", "r") as file:
    text = file.read()

text = text.lower()
text = re.sub(r'[^\w\s]', '', text)

words = text.split()

freq = {}

for word in words:
    freq[word] = freq.get(word, 0) + 1

with open("output.txt", "w") as file:
    for word, count in freq.items():
        file.write(f"{word}: {count}\n")

print("Word frequencies saved successfully!")
