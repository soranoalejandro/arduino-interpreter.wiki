# Welcome to the arduino-interpreter wiki!
***
## Why?
The goal of this project is pave the way for a resource limited arduino microcontroller to be able to parse high level languages as javascript or python and ultimately to have a virtual machine able to execute such code.

Even though full language support is out of the capabilities of the microcontroller to be practical, the goal is to at least have support for a simple subset of the functions of the full language, for example:

Being able to start a scrip from a file in a SD card or by opening a session via command line should support:


`var x = 5`  

`function PlusTwo(var number) {`  
`.    number = number + 2`  
`.    return number`  
`}`  

`x = PlusTwo (x)`

## The road
the steps for executing interpreted code in any environment can be simplified as:


see the following references:
* https://en.wikipedia.org/wiki/Lexical_analysis
* https://en.wikipedia.org/wiki/Abstract_syntax_tree
* https://tomassetti.me/parsing-in-javascript/