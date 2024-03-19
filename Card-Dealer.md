* Lab 2 - Card Dealer
* Author: Jamison Schmidt
* Date: 1/19/2024

***

This was the second lab assigned for the quarter, so it still involves many rudimentary programming elements. The main focus of this assignment was working with multiple classes.

***

The objective of this assignment was to create some aspect of a card game. I chose to focus on shuffling, dealing, and pair-detection. Three classes were involved: a CARD, a DECK, and a DEALER. The CARD object holds the type and value data for each card. The DECK object holds multiple CARD objects as given by the DEALER. The DECK can also perform operations to detect pairs, three-of-a-kind, and flush combinations with the CARD objects it carries. Lastly, the DEALER acts as the main class. It generates, shuffles, and distributes the cards to the dealers.

## Shuffling

I used the [Fisher-Yates shuffling algorithm](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle). This is good to know because it is perfectly random, and every card has an equal chance to be shuffled to a specific point in the deck.

## Dealing 

Dealing is dealt with by the main class. After creating a 52-card deck and a few DECK objects, the dealer shuffles the 52 cards and evenly distributes them. I implemented a few checks so that all decks get dealt the correct number of cards. However, This does not matter to the user as they do not have control over the parameters to set the number of decks and the number of cards dealt with for each deck.

## Evaluation

To increase the efficiency overall, the program checks all combinations at once, instead of first checking for pairs, then checking for three-of-a-kind, then checking for four-of-a-kind, and so on. This algorithm counts the number of occurrences for every suit and value on each card. Because there are only four suits, we can create a 1D integer array with four indexes, one for each suit. With this same principle, we can also create a 1D integer array with 13 indexes, one for each value. After iterating through each card and incrementing its index, we can count the values in the two arrays. For example, if an index in the array for suits is greater than or equal to five, we know that the deck has a flush in that respective suit.