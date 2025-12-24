# CS50 Problem Set 5 - Speller

This repository contains my solution for the Speller problem from Harvard's CS50 course. The program implements a spell checker that loads a dictionary of words into memory and then checks a given text file for misspellings using a hash table for high performance.

## Files

- `dictionary.c` : The core implementation file containing the logic for loading the dictionary, hashing words, checking for spelling errors, and unloading memory.

- `dictionary.h` : Header file defining the function prototypes and data structures used in dictionary.c.

- `speller.c` : The main driver program (provided by CS50) that manages input/output and measures the execution time of the dictionary functions.

- `Makefile` : Script to compile the project and link the necessary object files.

## Description

The program is designed to spell-check a file as efficiently as possible. It implements a Hash Table data structure to achieve constant-time lookup complexity on average.

The program performs the following steps:

- Load: Opens the dictionary file and reads words one by one. Each word is hashed to a specific index and inserted into a linked list at that index in the hash table (handling collisions via chaining).
- Check: Reads words from the input text file. Each word is hashed, and the corresponding linked list is traversed to see if the word exists. The check is case-insensitive.
- Size: Tracks and returns the total number of words loaded in the dictionary.
- Unload: Iterates through the entire hash table and frees all allocated memory for nodes to ensure no memory leaks occur.

## Output Behavior

The program outputs every misspelled word found in the text. After checking the entire file, it prints a summary of the statistics, including:

- WORDS MISSPELLED: Total count of errors found.
- WORDS IN DICTIONARY: Total words loaded.
- WORDS IN TEXT: Total words processed.
- TIME: detailed execution time for load, check, size, and unload operations.

## Example Run

```bash
./speller dictionaries/large texts/lalaland.txt
```

### Sample Output:

```bash
MISSPELLED WORDS

...
technicolor
...

WORDS MISSPELLED:     955
WORDS IN DICTIONARY:  143091
WORDS IN TEXT:        17756
TIME IN load:         0.03 s
TIME IN check:        0.01 s
TIME IN size:         0.00 s
TIME IN unload:       0.01 s
TIME IN TOTAL:        0.05 s
```

## How to Run

Compile the program using the provided Makefile:

```bash
make speller
```

Run the program with a specific text file (and optional dictionary):

```bash
# Default dictionary
./speller texts/lalaland.txt

# Custom dictionary
./speller dictionaries/small texts/cat.txt
```
