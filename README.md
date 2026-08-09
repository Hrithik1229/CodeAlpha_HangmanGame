# CodeAlpha Task 1 - Hangman Game

## Project Description

This project is a simple text-based Hangman game developed using Python as part of the CodeAlpha Python Programming Internship.

The player has to guess a randomly selected word one letter at a time. The game allows a maximum of 6 incorrect guesses.

## Features

* Contains 5 predefined words
* Randomly selects a word
* Allows the player to guess one letter at a time
* Displays the current progress of the word
* Tracks guessed letters
* Prevents duplicate guesses
* Validates user input
* Allows a maximum of 6 incorrect guesses
* Displays a winning or game-over message

## Technologies Used

* Python
* `random` module
* Lists
* Strings
* `while` loop
* `for` loop
* `if-else` statements
* User input and console output

## How It Works

1. A word is randomly selected from a predefined list.
2. The selected word is hidden using underscores.
3. The player enters one letter at a time.
4. If the letter exists in the word, it is revealed.
5. If the letter is incorrect, the incorrect guess count increases.
6. Duplicate letters and invalid inputs are rejected.
7. The player wins by guessing all letters before reaching 6 incorrect guesses.
8. The game ends when the word is guessed or the maximum number of incorrect guesses is reached.

## How to Run

Make sure Python is installed on your computer.

Run the following command:

```bash
python hangman.py
```

## Sample Output

```text
===== HANGMAN GAME =====
Guess the word one letter at a time.
You have 6 incorrect guesses.

Word: _ _ _ _ _ _
Guessed letters:
Incorrect guesses: 0
Enter a letter: p
Correct guess!

Word: p _ _ _ _ _
Guessed letters: p
Incorrect guesses: 0
Enter a letter: x
Wrong guess!

Word: p _ _ _ _ _
Guessed letters: p x
Incorrect guesses: 1

...

Congratulations!
You guessed the word: python
```

## Project Structure

```text
CodeAlpha_HangmanGame/
│
├── hangman.py
└── README.md
```
