# Word-Translation training

The point of this training is: program shows to user a foreign word (and plays its sound, if any) 
and five possible answers, and the user must choose the correct translation for this word. That's one round, 
training consists up to ten rounds (if there are enough words).

This training is focused on words' meaning knowledge.

Firstly answers are hidden to allow the user to remember the correct answer by himself/herself. 
This behavior could be switched off by the option in the program settings.

[[images/WordTranslationHidden.png|alt=hidden_answers]]

User must press "Show the options" button or press "Enter" key to see possible answers.

[[images/WordTranslationAnswers.png|alt=shown_answers]]

After this user can use button with the speaker to listen to the sound (if any).

Then user must choose one out of five possible answers and press respective button or number key. 
Or if user doesn't know the right answer they could press "I don't know" button.

After that program will show the correct answer by outlining the button with it with the green color.

[[images/WordTranslationRoundResult.png|alt=round_result]]

In this example user chose "mole" answer for the "café" word. Program shows that the correct answer is
"coffee; cafe; coffee house" whereas "mole" it's a wrong answer.

Also program shows word's context in the left-down corner and all word's 
[relations](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure#relations), "leche" in this example 
(one can see translations of the relations in the tooltips).

When the correct answer is shown user can press any answer buttons to listen to their sounds.

To move to the next round user must press "Next question" button or "Enter" key.

When all rounds of the training are finished user will see 
[training result window](https://github.com/Alex-D-Green/DDictionary/wiki/TrainingResultWindow).
