# Listening training

The point of this training is: program plays sound of a foreign word, and the user must correctly spell 
the foreign word by hear. That's one round, training consists up to ten rounds (if there are enough words).
Only words with the sound links will be selected for this type of training.

This training is focused on the knowledge of the spelling of the words and ability to recognize them by hear.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/Listening.png|alt=listening_initial_state]]

User can use button with the speaker to hear the sound again, or press "Ctrl+Space" keys.

After user listened to the sound he/she must write the answer in the answer field and press "Enter" key or
"Check the answer" button (user have two tries to write correct answer). Or press "I don't know" button.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/ListeningAnswer.png|alt=answer_of_the_user]]

Then program will show the right answer.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/ListeningRoundResult.png|alt=round_result]]

Also at the end of the round program shows word's context in the bottom of the window and all word's 
[relations](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure#relations), "leche" in the example 
(user can see their translations in the tooltips).

To move to the next round user must press "Next question" button or "Enter" key.

When all rounds of the training are finished user will see 
[training result window](https://github.com/Alex-D-Green/DDictionary/wiki/TrainingResultWindow).
