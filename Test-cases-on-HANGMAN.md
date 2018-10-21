# Test case 1.1: User can successfully play the hang man game.

## Use case 1

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md
* Test case 1.7
* Press “Start Game” button.``

### Output:

*	Rendered to game view. 
*	secret word is displayed.
*	Button “Quit game” is shown.

### Expected Results: 
*	The system shall render the game view.



# Test case 2.1: User provides a guess on the secret word.

## Use case 2

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md
*	Test case 1.7(login)
*	Test case 1.1 (play hangman)
*	Press on any letter in the alphabet.

### Output:

*	System prints out result right/wrong.

### Expected Results: 
*	System shall successfully display the right letter on the dashed line or first fail view.


# Test case 2.2: Disable button after the user provides a guess.

## Use case 2

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md
*	Test case 1.7 (login)
*	Test case 1.1 (play hangman)
*	Press on any letter in the alphabet.

### Output:

*	The clicked button shall be disabled and change colour to dark grey.

### Expected Results: 
*	System shall successfully disable clicked button.




# Test case 2.3: User provides a guess on a letter that is not in the word.

## Use case 2.1

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md

Work – hang man word.
Football – hang man word.
Bed – hang man word.
Tv – hang man word.

*	Test case 1.7(login)
*	Test case 1.1 (play hangman)

*	Press on any letter in the alphabet which does not contain in any word above.
*	You can see above which word is correct if you count the letters.


### Output:


*	System shall print out first fail view.


### Expected Results: 
*	System shall successfully display first fail view.


# Test case 2.4: User provides a correct guess.
## Use case 2.2

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md

Work – hang man word.
Football – hang man word.
Bed – hang man word.
Tv – hang man word.

*	Test case 1.7(login)
*	Test case 1.1 (play hangman)
*	Provide a guess that is correct, use the words above to see which guess is correct.
*	You can see above which word is correct if you count the letters.


### Output:


*	The guess will appear on the screen.


### Expected Results: 
*	System shall display the correct word.





# Test case 4: User wants to quit on an active game.
## Use case 3

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md

*	Test case 1.7(Login)
*	Test case 1.1 (play hangman)
*	Click on the button “Quit game”


### Output:

*	System will render the user to the logged in page.


### Expected Results: 
*	System shall successfully render the logged In view.




# Test case 5.1: User guesses the correct word.
## Use case 4

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md
Work – hang man word.
Football – hang man word.
Bed – hang man word.
Tv – hang man word.


*	Test case 1.7(Login)
*	Test case 1.1 (play hangman)
*	For example, if the system renders a word with two dashed lines it’s tv, you can find all the words above.
*	Click on letter t and v.

### Output:

*	System shall remove all buttons and display “You Guessed the correct word!”.


### Expected Results: 
*	System shall remove all buttons and display “You Guessed the correct word!”.




# Test case 5.2: User guesses wrong 6 times.
## Use case 4

### Input:

Log in with the user: https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md
Work – hang man word.
Football – hang man word.
Bed – hang man word.
Tv – hang man word.


*	Test case 1.7(Login)
*	Test case 1.1 (play hangman)
*	For example, if the system renders a word with two dashed lines it’s tv, you can find all the words above.
*	Click on letter that doesn’t contain in a word above 6 times.

### Output:

*	System shall remove all buttons and display “Game Over”.


### Expected Results: 
*	System shall successfully remove all buttons and display “Game Over”

