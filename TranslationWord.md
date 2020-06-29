# Translation-Word training

The point of this training is: program shows to user translation of a foreign word and five possible 
answers, and the user must choose the correct foreign word. That's one round, training consists 
up to ten rounds (if there are enough words).

This training is focused on words' meaning knowledge.

Firstly answers are hidden to allow user to remember the correct answer by himself/herself. 
This behavior could be switched off by the option in the program settings.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/TranslationWordHidden.png|alt=hidden_answers]]

Then user must press "Show the options" button on press "Enter" key to see possible answers.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/TranslationWordAnswers.png|alt=shown_answers]]

Then user must choose one of five possible answers and press respective button or number key. 
Or if user doesn't know the right answer he/she could press "I don't know" button.

After that program will show the correct answer by outlining the button with it with the green color.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/TranslationWordRoundResult.png|alt=round_result]]

In this example user chose "vidrio" answer for the "coffee; cafe; coffee house" translation. Program shows that 
the correct answer is "café" whereas "vidrio" it's a wrong answer.

Also program shows word's context in the left-down corner and all word's 
[relations](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure#relations), "leche" in this example 
(one can see translations of the relations in the tooltips).

When the correct answer is shown user can press any answer buttons to listen to their sounds.

To move to the next round user must press "Next question" button or "Enter" key.

When all rounds of the training are finished user will see 
[training result window](https://github.com/Alex-D-Green/DDictionary/wiki/TrainingResultWindow).
