### Concept
To be fast for consecutive characters and still be fast to recognize the first character of a new sequence.
It will have two main states:
* **Wait first** character
* **Wait consecutive** characters
At first the scanner starts in the state: wait first character.

In the following sequence `variable=25;` the scanner is waiting a **first** character and finds `'v'`, once it receives that first character it runs a sequence of comparisons to determine what type of sequence, or single character it may be.In the example we can identify 4 types of categorized character sequences or _lexemes_:
identifier `variable`, operator character `=`, number literal `25` and separator character `;`
