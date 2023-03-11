# Trainings

The knowledge of a word include four components:
1. Knowledge of the word's meaning;
2. Ability to spell the word correctly;
3. Ability to recognize the word by sound;
4. Ability to pronounce the word correctly.

The program allows to train the first three components.

| Training type      | Meaning | Spelling | Listening |
|--------------------|---------|----------|-----------|
| Translation - word | * |   |   |
| Word - translation | * |   |   |
| Words constructor  | * | * |   |
| Listening          |   | * | * |
| Sprint             | * |   |   |

To train listening skill clauses must contain valid sound links. These sounds will be useful not only
in "Listening" training but in the others trainings as well. These sounds will be played before or after
user gave an answer, thus user will be hear the correct pronunciation more frequently.

After user gave his/her answer the most of the trainings will show with the correct answer the word's context and 
[related words](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure#relations). Besides user will be
able to play sound as many times as it's needed. In a such way user gets all word's related information to 
better memorization.

To start a training one can use "Trainings" menu or Ctrl+F1 - Ctrl+F5 hot keys. Also of note that dictionary
(or the list of currently shown words to be precisely) must contain enough quantity of appropriate words for the 
given type of training.


## Picking up words for a training

Words for a training are picked up from ones that currently shown in the main window. Thus user can determine
a set of word by filtration (e.g. user can set certain word groups).

Then program picks up needed amount of the more appropriate words from the shown ones (considering word's 
[asterisk type](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure#word-asterisks), training statistic, 
date of the last training, etc.). Some words will be chosen randomly. The program goes through all words with 
an accent on hard ones for user.


## Trainings statistic

Program saves all user trainings statistic for a dictionary. This statistic could be seen in the related columns
of the main window (Meaning/Spelling/Listening score) or more detailed in the statistic window (Ctrl+F12).

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/Trainings.png|alt=statistic_window]]

This window contains all statistic by all types of trainings and shows some statistic for the last month
separately.


## Trainings history

User could see their last 150 trained words in the history window. It could be opened from Trainings menu (Ctrl+F11) 
or from Trainings statistic window (see above).

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/History.png|alt=history_window]]

This window contains list of trained word sorted by training date. Each line represents training attempt. 
It contains: date of training, word, word group, asterisk of the word, a mark whether the answer was correct or not 
and training type.

Note that word group and asterisk show current values (they could be different at the moment of training).

By double click on a line one could open 
[clause editing window](https://github.com/Alex-D-Green/DDictionary/wiki/AddingNewWords#adding-new-words) for selected word.

Word that were deleted are not shown in the list.