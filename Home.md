# Fallout Hacking Minigame
The idea is to recreate the terminal hacking minigame from the Fallout series.
The player is represented with a set of words, all the same length. They have to guess the password from this set of words. The words are displayed across two columns and have random non-alphanumeric characters interspersed between them.

When the player makes a guess, they are told how many of the characters of the guessed word were correct. A character is considered to be correct only if it appears in the same place as in the password. For example, if the password is "DISCARD" and the player guesses "DANGERS", they will be told that they got 2/7 correct as only the "D" in the first spot and the "R" in the 6th spot match the characters in the password in the same place.
The player has four attempts.

Finding matching pairs of brackets (e.g. (), [], {}, <>) has some special effects. Selecting a matching pair of brackets can remove a dud word by replacing it with dots, or it can reset the number of attempts the player has. Matching brackets must be of the same type. They can have other characters in between them but cannot have whole words in between. 

When the player hovers the mouse over a single character, only that character is highlighted. If the player hovers over a character that belongs to a whole word, the whole word is highlighted. If the character is part of a matching pair of brackets, the entire selection is highlighted.

![Hacking minigame screenshot from Fallout 4](https://oyster.ignimgs.com/mediawiki/apis.ign.com/fallout-4/d/d3/TerminalHacking.png?width=1920)
*Hacking minigame screenshot from Fallout 4*

## Generating and displaying the Text
The words are somewhat, but not completely, randomly interspersed between the other characters. The words appear somewhat evenly distributed and must have at least one other character in between them.

### Placing the Words
All the text is in an array, where each character, including the characters of the whole words, are each one element of the array.
Suppose the total number of characters including the whole words and miscellaneous characters is $N$ and there are $M$ words, each $L$ characters long. We can divide the string into $M$ chunks of length $C = N/M$. It must be that $C > L$, otherwise we can't even fit all the words in. Specifically $C \geq L + 1$ so that there is at least one character between whole words.
So in the array, the *i*th word appears starting at index $i \times C$. To add some randomness, we add a random value between $0$ and $C-L-1$ to the starting position of each word.

### Displaying the Text
The text in the original game is displayed across 2 columns, each with 16 lines and each line with 12 characters. 
The `ColumnWrapper` component receives the array of characters and is responsible for dividing it among the Columns.
In turn, the `Column` component is responsible for dividing the characters it receives as a prop among its Lines.

### Highlighting the Text
Only the top level `App` component that has access to the entire array of characters can handle the logic for highlighting words, since a word can appear across different lines or different columns. But drilling props down from `App` through `Column` and `Line` is cumbersome. 
Instead of just having an array of raw characters, we map this to an array of `Character` components, and its this array of `Character`s that get passed to the `Column` and `Line` components as described above. 

The `Character` component receives `handleMouseEnter` `handleMouseLeave`, `handleClick` and `className` (to determine if it should be highlighted or not) props directly from `App`, so we can easily determine if the character is part of a whole word or part of a matching pair of brackets and we can highlight the whole selection and take the appropriate actions.


## Gameplay: Finding matching brackets
Brackets must be of the same type, appear on the same line and have no whole words between them.
If we know the index relative to the whole array of the selected character, we can easily calculate the index of the character at the start and end of the line. If the selected symbol is an open bracket, we search from that character until the end of the line for the matching close bracket. And if the selected character is a close bracket, we search from the start of the line up to that character for the corresponding close bracket.
In either case, we're searching the array for a specific character between a start and end index.
If a matching pair of brackets is found, we can then check if a word appears in between. Since we know the starting position of every word, this is straightforward.