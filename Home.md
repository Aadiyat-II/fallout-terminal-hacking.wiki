# Fallout Hacking Minigame
The idea is to recreate the terminal hacking minigame from the Fallout series.
The player is represented with a set of words, all the same length. They have to guess the password from this set of words. The words are displayed across two columns and have random non-alphanumeric characters interspersed between them.

When the player makes a guess, they are told how many of the characters of the guessed word were correct. A character is considered to be correct only if it appears in the same place as in the password. For example, if the password is "DISCARD" and the player guesses "DANGERS", they will be told that they got 2/7 correct as only the "D" in the first spot and the "R" in the 6th spot match the characters in the password in the same place.
The player has four attempts.

Finding matching pairs of brackets (e.g. (), [], {}, <>) has some special effects. Selecting a matching pair of brackets can remove a dud word by replacing it with dots, or it can reset the number of attempts the player has. Matching brackets must be of the same type. They can have other characters in between them but cannot have whole words in between. 

When the player hovers the mouse over a single character, only that character is highlighted. If the player hovers over a character that belongs to a whole word, the whole word is highlighted. If the character is part of a matching pair of brackets, the entire selection is highlighted.

![Hacking minigame screenshot from Fallout 3](https://static.wikia.nocookie.net/fallout/images/7/74/Terminal.jpg/revision/latest?cb=20170919035537)


