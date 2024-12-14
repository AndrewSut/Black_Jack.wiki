Blackjack Wiki Page
***
# Project Description
The Project I tried to create, is a model of the classic casino game blackjack. The overall goal of the game is the same as the casino game, however there is not a betting system so you wont lose money nor chips. The game contains you the player, and the dealer. You are delt two cards and either have the options to stand(not take another card) or hit (take another card) with your goal being to beat the dealers number and get as close to 21 without going over that and busting which results in an immediate loss. You have the option to keep hitting but be careful to not go over 21. Likewise the dealer will take two cards for himself and he will try to get as close to 21 as possible, however he has a rule that he has to stop hitting when his cards add up to 17 or more. Lastly whoever has a higher value of cards wins that game, if you bust you will lose, if you have not busted and the dealer bust you win, or if you and the dealer end with the same value of card values you "push" which means a draw.
# Background Information
Blackjack is often times more of a game of luck and random chance. There are more rules for the player to understand before playing the game. 
### Key rules to consider:
Card Values: Cards 2-10 are worth their face value. Face cards (King, Queen, Jack) are worth 10. Aces can be worth 1 or 11, depending on the hand’s total value. 
### Verilog Overview: 
Verilog is used to describe and simulate the digital circuits. For my project of Blackjack I need to design a finite state machine (FSM) to manage game states. Implement logic to handle decision-making for the dealer. Implement Registers and Wires to manage data storage and signal routing. Inputs for the player controls of the signals "hit" or "stand" and Clock and reset signals for the system. Outputs for the seven segment displays that show the player and dealers hand, and the game status (Player win, dealer win, or draw). Components to deal the cards randomly, and the dealer AI. And lastly, to make a testbench to simulate the design
# Design Description
I split my design into multiple modules and will be described below:
## alu_with_reg:
Inputs and Outputs:
Inputs: Clock (CLOCK_50), Reset (KEY[3]), Start (SW[2]), Player actions (~KEY[1] for Draw, ~KEY[0] for Fold), and a Player/Dealer selector (SW[0]).
Outputs: LED indicators (LEDR), Seven-segment display outputs (HEX0 to HEX5), and game state signals.

Game States (FSM):
The game logic is organized into states, implemented using a finite state machine (FSM). States include:
START: Initialize and prepare the game.
START_LSFR: Generate a seed using an LFSR (Linear Feedback Shift Register).
CREATE_DECK: Populate the card deck randomly.
SERVE_TWO: Deal the initial two cards to the player and dealer.
PLAYER_TURN: Await player actions (Draw or Fold).
PLAYER_DRAW: Player draws a card.
DEALER_TURN: Dealer's turn to play.
DEALER_DRAW: Dealer draws a card.
PLAYER_BUST/DEALER_BUST/LOSS: Handle end states (e.g., player/dealer bust or loss).

Deck and Hands:
deck[11:0]: Holds the shuffled deck of cards (4-bit values).
player_hand and dealer_hand: Arrays for the cards in the player's and dealer's hands.

Aces Handling: Additional registers track the number of aces for flexible scoring (11 or 1).

Randomization (LFSR):
Two LFSR instances (lfsr_seed and lfsr_cards) are used for generating random seeds and random card values, simulating a shuffled deck.

Game Logic:
Deck Creation: Random cards are added to the deck with ace information (deck_aces).
Player Actions:
Draw: A card is drawn from the deck and added to the player's hand. The player's score is calculated, and if it exceeds 21, the player is marked as busted.
Fold: Ends the player's turn, transitioning to the dealer's turn.
Dealer Actions:
Draw until their score is higher than the player's, adhering to Blackjack rules.
Scoring and game-ending conditions (busted, loss, etc.) are calculated in respective states.

Delays:
Simulates time delays between operations, such as serving cards and handling input actions, using timers (timer, timer_2).

Display and Outputs:
The game state is visually represented using LEDs (LEDR) and seven-segment displays (HEX0 to HEX5).
Displays show the player's or dealer's hand based on the SW[0] toggle.
## lfsr_cards:
This module implements a Linear Feedback Shift Register (LFSR) with a few modifications and additional logic, including a mechanism to detect when the output matches a specific value (representing the presence of an "ace"). Here's an explanation of the key components and behavior of the module:

Inputs and Outputs
Inputs:
clk: Clock signal, drives the operation of the LFSR.
reset: Active-low reset signal. Resets the LFSR state to a fixed value.
enable: Controls whether the LFSR operates (shifts) on the clock edge.
seed: Used when the LFSR is not enabled, to load a value.

Outputs:
ace_pres: A flag indicating whether the output value equals 1 (4'd1).
out: A 4-bit value representing the current state of the LFSR.

Internal Signals
lfsr_reg: A 4-bit register holding the current state of the LFSR.
feedback: A wire representing the feedback bit for the LFSR. It is computed as the XOR of the most significant bit (lfsr_reg[3]) and the least significant bit (lfsr_reg[0]). This corresponds to the feedback polynomial x^4 + x + 1

Behavior-
Reset (reset == 0):
When the reset signal is active (low), the LFSR state is initialized to 4'b1010 (fixed non-zero value to avoid locking the LFSR in an all-zero state).
The output (out) is cleared to 4'b0000.

Enabled Operation (enable == 1)-

Shift and Feedback:
The LFSR shifts its bits to the right.
The feedback bit (feedback) is shifted into the least significant bit (LSB).
The operation ensures the LFSR maintains a pseudo-random sequence.

Clamping:
If the LFSR state becomes greater than 10 (4'd10), the most significant bit (lfsr_reg[3]) is forced to 0.
If the LFSR state becomes zero, it is forced to 1 to prevent locking up at zero.

Output Update:
The current LFSR state is assigned to out.

Ace Detection:
If out == 4'd1, the ace_pres flag is set to 1.
Otherwise, ace_pres is cleared (0).
Disabled Operation (enable == 0):

The LFSR state is set to the seed input.
The output (out) is cleared to 4'b0000.

## lsfr_seed

This module implements a 4-bit Linear Feedback Shift Register (LFSR) that operates with a clock signal and can be reset or enabled for operation. Here is an explanation of how it works:

Inputs and Outputs

Inputs:

clk: Clock signal that triggers the LFSR operation on its rising edge.
reset: Active-low reset signal. Resets the LFSR state to a predefined value.
enable: Enables the LFSR's shift and feedback operation when set to 1.

Output:

out: A 4-bit output that reflects the current state of the LFSR.
Internal Signals
lfsr_reg: A 4-bit register holding the current state of the LFSR. This register updates on every clock cycle when enabled.
feedback: A wire that computes the feedback bit using the XOR of the most significant bit (lfsr_reg[3]) and the least significant bit (lfsr_reg[0]). This corresponds to the feedback polynomial x^4 + x + 1.

Behavior-

Reset (reset == 0):
When the reset signal is active (low), the LFSR is initialized to a fixed state:
lfsr_reg is set to 4'b0101 (a non-zero value to prevent lockup in an all-zero state).
out is set to 4'b0001.

Enabled Operation (enable == 1):
Shift and Feedback:
The LFSR shifts its bits to the right.
The feedback bit is inserted into the least significant bit (LSB) of lfsr_reg.
Output Update: The current state of lfsr_reg is assigned to out.

Disabled Operation (enable == 0):
In this case, the LFSR does not shift or update, and its state remains unchanged.
LFSR Feedback Polynomial
The feedback polynomial used here is 
x^4 + x + 1, which is implemented by XORing lfsr_reg[3] (most significant bit) with lfsr_reg[0] (least significant bit). This generates pseudo-random sequences of numbers based on the current state.

## seven_segment
This Verilog module drives six 7-segment displays, converting six 4-bit binary inputs (i0 to i5) into corresponding 7-bit patterns (o0 to o5) to light up the seven segment display. 

Input-Output Mapping:
Each input (i0 to i5) corresponds to one display.
Outputs (o0 to o5) are 7-bit signals determining which segments are lit.

Display Logic:
A case statement maps each 4-bit input (values 0–13) to a specific 7-segment encoding:
(0–9): Display digits.
(10–13): Display hexadecimal letters (A–D).
Default: Turns off the display for unsupported inputs.

# Results
The results of our project were that we at first had code working for just the player before we implemented the dealer with it showing the randomly shuffled cards that it got delt and would add another card if you hit and would not if you hit "stand". Once we implemented the dealer into the code we ran into the issue that our finite state machine would get stuck in states so it would not deal cards to either the player nor the dealer. We had led lights programmed to see what states the finite state machine was in but it would get stuck in the second state which would shuffle the cards. Even though the dealing of cards was an issue we were able to assign a switch that would switch the seven segment display from the players hand to the dealers hand which worked. I was unable to solve this problem or recode this section leaving our game unable to work properly.
### Possible Changes:
If I were to change aspects of this project I would first use a different design of developing how the dealing of cards worked that would implement a 4 deck system with 2 decks for the player and 2 for dealer. These decks would each contain a set of hardcoded value of cards where the first pair of decks for dealer and player would pull from the cards randomly and assign two cards for each the dealer and player. Next the second pair of decks would be pulled from randomly to assign the cards to either the dealer or player after they hit. Also a second aspect I would change would be to have a vga output to show a game screen to make it easier for someone playing the game.
# Conclusion
In conclusion, I created a game in Verilog code that did not end up working, but however had the ideas to mimic the components of the casino game blackjack. It contained buttons to "hit" and "stand" and also a way to see the player deck and the dealers deck by using a switch. Ultimately, the game is coded but at this point does not work.
## Pictures