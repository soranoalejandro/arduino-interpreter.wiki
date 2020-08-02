# Files needed for the scanner/lexer

## **"ascii_codes.h"**
Short names for referring to ascii symbols in the rest of the program, so instead of writing ` '*' ` in the program we can write ` ak `, short for asterisk, or ` nl ` instead of new line character ` '\n' `.  
## **"ascii_and_variable_names.h"**
C macros to shorten character validation and comparisons:  
` _lc_(c); ` compare if 'c' is a lower case character, ` _nu_(c); ` compare if 'c' is a number digit,  
` _id_sy_(c); ` compare if 'c' is a valid symbol for variable names in Javascript ` $ and _ ` are valid at the start, middle or even as the only character in a variable or function name in Javascript.  
## **"lx_token_types.h"**
type of character sequences that the first and second stages of the lexer can recognize, its used to know the type of characters that its expecting to receive.  
Some of this sequences will not be output to latter stages and will be discarded after recognition, like white spaces character `WS` by example.  
`UK` unknown, waiting first character, `LC` lowercase string, `UC` uppercase string, `ID` valid JS or PY variable or function name, `NUM` number literal, `STR` string between '' or "" quotes, `EQ` equal operator, `MTH` mathematical operator +-*/% ...and many more.