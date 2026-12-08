# Ivy's Blackjack

This is my Blackjack program for Hack Club Folktale! Don't worry, theres no real money involved.

## You will need:

* The latest version of Python
* Some basic knowledge of probability (optional)

## How to play: Rules of Blackjack

Blackjack is a relatively simple card game. You start with 2 cards and a bet; the dealer starts with 1 card. Each numbered card is worth its value, face cards are all worth 10, and aces can be considered either 11 or 1. The objective of the game is to get a total higher than the dealer whilst making sure you don't go over 21. After the cards have been dealt, you can either hit or stand. Hitting draws another card for you, increasing your total, but if you go over 21, you lose. You can choose to stand after hitting, but not the other way around. When you stand, it is now the dealer's turn. In Blackjack, the dealer must draw if they are below 17, and must stand if they are above 17 and below 21. If the dealer 'busts', that is to say, loses, then you win, and your bet is returned doubled. If the dealer ties with you, your bet is returned, and if you bust, then your bet is not returned.

## How to play: The Game Itself

The program starts by asking you if you would like to skip bet confirmations. All this does is ask you "are you sure" when placing a bet. Note that in all instances of a y/n prompt, saying 'yes' or 'no' as opposed to 'y' or 'n' will be accepted as their respective inputs. The very next step is placing a bet. Most variations of 'all in' work for this if that's what you want to go for. Note that when entering your bet in the wrong format will omit the first character from the bet. This is intentional, as python generally does not like non-numbers acting as numbers. This is also why entering nothing at all or even a string of letters crashes the game, even with bet confirmation. After placing a bet, the game starts. 'h' or 's' will also work in place of 'hit' or 'stand'.