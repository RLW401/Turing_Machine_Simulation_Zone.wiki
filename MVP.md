# Turing Machine Simulation Zone features

## Turing Machines
### A user can create a Turing machine by specifying the following properties
- name: a descriptive name for the machine (e.g. "binary adder")
- blank_symbol: the symbol used to represent a blank square on the machine's tape. Users will select from a dropdown including '#', ' ', and '0'. The default value will be '#'.
- alphabet: the set of non-blank symbols the machine can read and write. Must contain at least one character and cannot contain the symbol chosen as the blank. 
- init_tape: the string of symbols initially on the tape of the machine, from the leftmost non-blank symbol to the rightmost non-blank symbol. The symbols may be interspaced with blanks and the string may be empty, in which case the tape is blank. The read/write head of a newly initialized machine with a non-blank tape will always start scanning the leftmost non-blank symbol. 
### A user can edit a Turing machine by 
- changing any of the above properties
- by adding various internal states to the machine. 
 - The states can be given short codenames (e.g. q0, q1, q2, etc.) or descriptive names (for example, a binary adder might have an internal state called "carry"). Users can also edit the machine by specifying the initial state (required before machine instructions can be created) and the halting state (not required, but if specified it must not be the initial state). 

## Machine Instructions


