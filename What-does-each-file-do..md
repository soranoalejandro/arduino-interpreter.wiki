# Files needed for the scanner/lexer

## **"ascii_codes.h"**
Short names for referring to ascii symbols in the rest of the program, so instead of writing ` '*' ` in the program we can write ` ak `, shot for asterisk, or ` nl ` instead of new line character ` '\n' `.  
## **"ascii_and_variable_names.h"**
C macros to shorten character validation and comparisons:  
` _lc_(c); ` compare if 'c' is a lower case character, ` _nu_(c); ` compare if 'c' is a number digit,  
` _id_sy_(c); ` compare if 'c' is a valid symbol for variable names in Javacript ` $ and _ ` are valid at the start, middle or even as the only character in a variable or function name in Javacript.