# Main window

Data in the main window is shown in form of table where each row represents a clause (a word). Properties of the clause
are separated on columns. User can reorder these columns, change their width and sort clauses by certain criteria 
(by clicking column's header).

The most of the columns are quite obvious and contain clauses' properties 
(see [Dictionary structure](https://github.com/Alex-D-Green/DDictionary/wiki/DictStructure)).

Less straightforward columns are: 
* Play - button to play clause's sound (if link was set);
* Relations - words those have relations with this one, user can edit relations by clicking link in this column;
* Show relations - button to set up filter that shows only this word and all related words;
* Watched count - the count the word was watched ([see watch counter below](MainWindow.md#watch-counter));
* Meaning score - percent of success in trainings those check knowledge of meaning of this word;
* Spelling score - percent of success in trainings those check knowledge of spelling of this word;
* Listening score - percent of success in trainings those check audio recognition of this word.

For all score columns the higher percent means the better result.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/MainWindow.png|alt=main_window]]


## Watch counter

Each time the user opens clause's edit window or [info window](MainWindow.md#info-popup) 
the clause's watch count is incremented (but only once per day). So that, the frequently user watch information 
about a word the more its watching count will be.


## Filtration of the words

In the top left corner of the main window are placed controls of filtration.

Left most button allows select all clauses in the window or clear selection (by second click).

Then goes filtration field. User can write a text in it and the program remains only clauses which properties
contain this text, and cells with the text become highlighted. For example in the image below the user entered "ab" 
text, this text presents in "**ab**rigo" and "pal**ab**ra" words themselves. Clause "refugio" remained because it contains 
relation "**ab**rigo", and "volar" clause remained because it contains context "vol**ab**an piedras". Note that clauses
those match by word itself (like "abrigo" and "palabra") always will be in the top rows.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/MainWindowFiltration.png|alt=main_window_filtration]]

One can use underscore wildcard symbol to describe any later e.g. "a_r" will match with words "**abr**igo", "c**aer**", 
"pal**abr**a", etc.

Next to the text filtration field goes groups filtration list. It allows to set clauses of what group[s] should be 
shown in the table.

[[https://github.com/Alex-D-Green/DDictionary/wiki/images/MainWindowFiltrationGroups.png|alt=main_window_filtration_groups]]

These conditions are combined if they were set together, whereas "Show relations" button replace any other filtration 
criteria.

Then goes clear filter button that removes filtration criteria and all words will be shown after that. If this button is 
pressed with Alt key then it clears sorting order instead.

At the bottom on the window there is a status bar that contains "Total words", "Shown words" (the other words are hidden 
by filter) and "Selected words" counters.


## Info popup

## Main commands
