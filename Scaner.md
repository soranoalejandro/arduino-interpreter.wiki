### Concept
To be fast for consecutive characters and still be fast to recognize the first character of a new sequence.
It will have two main states:
* **Wait first** character
* **Wait consecutive** characters
At first the scanner starts in the state: wait first character.

In the following sequence `variable=25;` the scanner is waiting a **first** character and finds `'v'`, once it receives that first character it runs a sequence of comparisons to determine what type of sequence, or single character it may be.  
In the example we can identify 4 types of categorized character sequences or _lexemes_:  
> identifier `variable`, operator character `=`, number literal `25` and separator character `;`  

Then back to the example, it compares `'v'` and determines it is the start of a possible variable or function identifier, then it set state to wait **consecutive** character, and also sets the type of sequence it is expecting to 'identifier'.  
For the next character 'a' the scanner is already in the wait **consecutive** character state so it first compare/selects the function to verify if 'a' is character that can be part of the 'identifier' type of sequence. In the case it is -it is the case with `'a'`- it keeps the state of waiting **consecutive** character, and in the case it can't be part of the 'identifier' sequence -when it gets to the equal sign `=`- it gives for ended that sequence and must emit a code indicating it has received an 'identifier' to the next process in the chain.  
After ending a sequence