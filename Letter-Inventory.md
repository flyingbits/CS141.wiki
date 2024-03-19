* Lab 3 - Letter Inventory
* Author: Jamison Schmidt
* Date: 1/23/2024

***

This lab focused mainly on parsing, storing, and modifying data.

***

This program takes in user input, parses it, and then allows the user to modify it further. The LetterInventory class is meant to only contain integers, so all non-characters must be removed from the user input. For me, this was a good introduction to Java regex. After a LetterInventory has been instantiated with new data, the user can perform the following actions: add, subtract, set, get, and size.

## Add

Adds another LetterInventory to the current LetterInventory.

## Subtract

Removes the characters from another LetterInventory to the current LetterInventory. The minimum value is set to zero because there can be no negative occurrences for each character.

## Set

Sets the number of occurrences for a given letter.

## Get

Retrieves and returns the number of occurrences for a given letter.

## Size

Returns the size of the entire LetterInventory object. To increase the speed of output, the size is saved to a variable instead of calculated by iterating through every letter in the object
