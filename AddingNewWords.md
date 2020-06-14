# Adding new words

To add a new clause into the dictionary one can use a button in the top left corner of the main window, menu command 
or just press Ctrl+W.

Window (with some data) for adding/editing [clauses](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure) 
is shown below.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/AddingNewWords.png|alt=clause_editing_dialog]]

In this example from top to bottom are shown:
* Word's group selector ([see word groups](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure#word-groups)) - **"D"**;
* Word itself - **"hierro"**;
* Below it buttons [to set up sound link](AddingNewWords#sound-link), play the sound and a field for transcription - **"empty in this example"**;
* Next rows with [translations](AddingNewWords#translations) - **"iron (n)"** and **"iron (v)"** and button to add new ones;
* Next context filed - **"also - de fierro"**;
* And finally "Delete", "Add new" and ["Save"](AddingNewWords#saving-data) buttons in the bottom of the window.

In the right side of the window relations are resided. One add/remove/change them by clicking on "[Add/Edit]" link or
by clicking on any of them. When the mouse is placed over a relation row its translations will be shown in a tooltip. 
Also see [adding relations](https://github.com/Alex-D-Green/DDictionary/wiki/AddingRelations).


## Sound link

User can set a sound link for the word. This link is supposed to contain pronunciation of the word.
Link could reference a local sound file (e.g. mp3, wav, etc) or be a web link.

This sound will be played automatically every time the word appears in this window or in the 
[info popup](https://github.com/Alex-D-Green/DDictionary/wiki/MainWindow#info-popup) (if it's not switched off in the settings).

Remote files are cashed locally once the sound was played.

To set or change link user must press the left most button in the row of controls below the word field, and after that
enter data into link window.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/AddingNewWordsSound.png|alt=sound_link_dialog]]

In the middle of the window is field for the link. To choose local file one can use "Browse local" button.
Refresh button allows to update file in the cache (for remote files).


## Translations

The section of translations includes zero or several possible translations of the word, one per row.
"Up" and "Down" buttons of the each row allow to change position of the translation. 
More used one are supposed to be higher in the list.

"X" button removes translation.

Click on the translation link opens translation edit window.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/AddingNewWordsTranslations.png|alt=translation_editing_dialog]]

Besides the translation itself one can set the part of the word (noun, adjective, etc) for the translation. Part of the word
are shown (in the short form) in many places.

To add a new translation "Add translation" and the same window are used.


## Words review

On the left and right from the word's group selector "Next"/"Previous word" buttons are placed. They allow to go through 
the list of all words **those are shown in the main window, in the same order**. This can be useful for review of 
the words one by one. Every time a user view a word in this window word's 
[watch counter](https://github.com/Alex-D-Green/DDictionary/wiki/MainWindow#watch-counter) is increased.


## Saving data

Any changes (including in translations and in relations) will be saved **only by "Save" button** in the right bottom 
of the window.

Dates of adding and updating of the word will be set automatically.