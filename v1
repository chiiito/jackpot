"""
Imports
"""

# Import
import time
import random
import tkinter as tk
from tkinter import messagebox

"""
Variables
"""

# Var that tells if game is on
on = False

# Player's turn
turn = True

# Who the player is pointing at
point = None

#Player's choice of numbers
pchoice = None

#NPC's choice of what number they pick
nchoice = None

# NPC's choice of who to point
"""
0 = At themselves
1 = At opponent
"""
npoint = None

# Player lives
plives = 5

# NPC lives
nlives = 5

# Amount of turns pointed at self
dice_amount = 1

# Player's card variable
pcard = 0

# NPC's card variable
ncard = 0

# Player shuffle choice
pshuffle = None

# NPC shuffle choice
nshuffle = None

# Pot variable
pot = None

# NPC pot variable
npot = None

#Player queen uses
pqueen_uses = 1

#NPC queen uses
nqueen_uses = 1

# Player's and NPC's choice of number
num_picked = None

# Player's debt
pdebt = 0

# NPC'S debt
ndebt = 0

# First round of card shuffle
first_shuffle = True

# Player's A card
p_a_card = 2.5

# NPC'S A card
n_a_card = 2.5

"""
Sudden death = if they get shot once, no matter amount of lives, they lose the game
"""

# Player sudden death
p_sudden_death = False

# NPC sudden death
n_sudden_death = False

"""
Functions
"""

# 1/6
def chance(n):
    return random.randint(1,6)

# 50/50
def coin_flip(n):
    return random.randint(0,1)

# 1/52
def cardchance(n):
    return random.randint(1, 13)

# Card number to name assigner
def cardtype(c):

    # Assign card type based on number selected by cardchance
    cards = ["Joker", "A", 2, 3, 4, 5, 6, 7, 8, 9, 10, "Jack", "Queen", "King"]

    # C = card type
    c = (cards[c])
    return c

def gun_result(result):
    """
    Checks if the player's choice matches the 1/6 chance.
    Returns a number depending on whether it does or doesn't

    npc = pointed at npc and went off
    user = pointed at user and went off
    blank = pointed at npc or player and didn't go off
    """
    global dice_amount
    
    # Runs the loop for every dice rolled
    for _ in range(dice_amount):

        # If the number picked matches the dice number
        if(result == chance(1)):

            # If the npc is shot
            if(point == "opp" or npoint == 0):
                dice_amount = 1
                return "npc"

            # If the user is shot
            elif(point == "self" or npoint == 1):
                dice_amount = 1
                return "user"
            
    # Otherwise, blank
    return "blank"

def turn_manager(result, card):
    """
    Manages whether its the next turn or not

    next = end turn
    again = repeat turn
    """
    
    global dice_amount

    time.sleep(2)

    # If someone is shot, announce "Jack" or "Jackpot"
    if(result == "npc" or result == "user"):

        # Announce "Jackpot" if the player has a Jack card and its their turn or if the npc has a Jack card and its their turn
        if((pcard == "Jack" and turn == True) or (ncard == "Jack" and turn == False)):
            print("Jackpot.")

        # Otherwise, simply announce "Jack"
        else:
            print("Jack.")
            
        time.sleep(1)

    # If the npc is shot, return the info to the lives manager and tells the program the gun holder's turn is over.
    if result == "npc":
        lives_manager(result)
        return "next"

    # If the user is shot, return the info to the lives manager and tells the program the gun holder's turn is over.
    elif result == "user":
        lives_manager(result)
        return "next"

    # If the gun was pointed at one's self and the gun doesnt go off, return the info to the lives manager and tells the program the gun holder can go again.
    elif result == "blank" and (point == "self" or npoint == 0):
        print("Nothing happened.")
        time.sleep(1.5)
        print("Another dice is added into the machine.")

        # Adds 3 more dice into the machine if the gun holder has a King card
        if(card == "King"):
            dice_amount += 3

        # Otherwise, add 1 more dice into the machine
        else: 
            dice_amount += 1
        return "again"

    # If the the gun was pointed at the opponent but the gun didnt go off, return the info to the lives manager and tells the program the gun holder's turn is over.
    else:
        print("Nothing happened.")
        return "next"

def npc_card_decide(choice):
    """
    choice -> nshuffle

    choice 0: No shuffle
    choice 1: Yes shuffle
    
    """
    
    global turn
    
    
    if(pcard != 0 and ncard != 0):

        # NPC wants cards because it has none
        if(ncard == 0):
            choice = 1
            time.sleep(1.5)
            print("I choose to shuffle the cards.")
            
        # NPC doesnt want to shuffle because it has a winning card
        elif(ncard == "Jack"):
            choice = 0
            time.sleep(1.5)
            print("I choose not to shuffle the cards.")

        # elif(ncard == "Q" or ncard == "K"):
        elif(ncard == "A"):
            choice = 1
            time.sleep(1.5)
            print("I choose to shuffle the cards.")

        elif(ndebt > 44):
            choice = 0
            time.sleep(1.5)
            print("I choose not to shuffle the cards.")
            
        # NPC picks
        elif(pcard != 0):
            # Card decider
            choice = coin_flip(nshuffle)

            # No shuffle
            if(choice == 0):
                time.sleep(1.5)
                print("I choose not to shuffle the cards.")

            # Yes shuffle
            elif(choice == 1):
                time.sleep(1.5)
                print("I choose to shuffle the cards.")
                
        turn = True
                
    return choice

def card_shuffle_and_pot(pot):
    global pcard
    global ncard
    
    time.sleep(1.5)
    
    # Shuffle user's cards and NPC's cards
    if(pshuffle == "y" and nshuffle == 1 or first_shuffle == True):
        pcard = cardtype(cardchance(pcard))
        ncard = cardtype(cardchance(pcard))
        tk.messagebox.showinfo("You recieved a card!", f"You flip your card and see the symbol [{pcard}] on it.")

    # Asks user if they'd like to call pot
    time.sleep(1)
    return input("Would you like to call pot? (Y/N) ")

def pot_checker():
    global ncard
    global pcard
    global npot

    # Player
    
    # If player calls pot and ncard is Jack
    if(pot == "y" and ncard == "Jack"):
        time.sleep(2)
        print("Pot.")
        ncard = 0
        lives_manager("npc")

    
    # If player calls pot and ncard isnt Jack
    elif(pot == "y" and ncard != "Jack"):
        time.sleep(2)
        print("Blunder.")
        lives_manager("user")
        
    # Doesnt call
    else:
        pass

    # Only calls pot of user says no to shuffling
    if(pshuffle == "n"):
        
        # Randomizes chance of NPC calling pot
        npot = chance(npot)

        # If npc calls pot and card is jack
        if(npot == 6 and pcard == "Jack"):
            time.sleep(2)
            print("I call pot.")
            time.sleep(1)
            pcard = 0
            lives_manager("user")

        # If npc calls card but card isnt jack
        elif(npot == 6 and pcard != "Jack"):
            time.sleep(2)
            print("I call pot.")
            time.sleep(1)
            lives_manager("npc")

    # Doesnt call
    else:
        pass

def debt_manager(card, debt, card_holder):
    """
    Function responsible for adding debt into one's balance based on the card they have
    """
    
    global first_shuffle
    global p_a_card
    global n_a_card

    # If they both decide to shuffle. If it's first turn, give card anyway.
    if(pshuffle == "y" and nshuffle == 1 or first_shuffle == True):

        # Tells program that it's neither's first turn
        first_shuffle = False

        # Reset the A card's special ability 
        p_a_card = 2.5
        n_a_card = 2.5
        
        # If the card is a number card then add debt based on the number of the card
        if(card != "A" and card != "Queen" and card != "King" and card != "Jack"):
            return debt - card

        # If the card is A, then return the information of the debt and the who is holding the card to the A to debt converter
        elif(card == "A"):
            return A_to_debt_converter(debt, card_holder)

        # Otherwise, if its a face card, add 10 to the amount of debt they have
        else:
            return debt - 10

    # If the card is A and cards arent shuffled, then return the information of the debt and the who is holding the card to the A to debt converter
    elif(card == "A"):
        return A_to_debt_converter(debt, card_holder)

    # Otherwise, don't add any debt
    else:
        return debt
    
def A_to_debt_converter(debt, card_holder):
    """
    Function doubles the amount of debt the A card gives every round
    """
    global p_a_card
    global n_a_card

    # Adds debt to the user
    if(card_holder == "user"):
        # Double the amount of debt it gives
        p_a_card = p_a_card * 2
        return debt - p_a_card

    # Adds debt to the npc
    if(card_holder == "npc"):
        # Double the amount of debt it gives
        n_a_card = n_a_card * 2
        return debt - n_a_card


def lives_manager(shot):
    """
    Function responsible for removing lives based on who is shot
    And keeps tract of the card's special abilities' effect of the amount of lives subtracted.
    """
    
    global nlives
    global plives
    global pcard
    global ncard

    # If shot is towards NPC
    if(shot == "npc"):

        # If NPC doesn't have a queen card
        if(ncard != "Queen"):
            
            print("BANG!")

            time.sleep(0.75)


            # If it's NPC's turn and the npc's card is jack or it's sudden death: then instant kill
            # Or if player's turn and their card is jack or it suddent death: then instant kill
            if(((ncard == "Jack" or n_sudden_death) and turn == False) or ((pcard == "Jack" or n_sudden_death) and turn == True)):
                nlives -= 5

            # If it's NPC shoots itself and they have a king card, then remove 2 lives and their card
            elif(ncard == "King" and turn == False):
                nlives -= 2
                ncard = None

            # Otherwise remove 1 life, as usual
            else: 
                nlives -= 1

            # Announce amount of lives
            if(nlives > 1):
                print(f"I have {nlives} lives left.")
                
            elif(nlives == 1):
                print(f"I have {nlives} life left.")
                
        # If NPC has a queen card then lives wont be subtracted 
        else:
            time.sleep(1.5)
            print("But nothing happened.")
            ncard = None

    # If shot is towards user        
    if(shot == "user"):

        # If user doesnt have a queen card
        if(pcard != "Queen"):
            print("BANG!")
            
            time.sleep(0.5)

            # If it's NPC's turn and the npc's card is jack or it's sudden death: then instant kill
            # Or if player's turn and their card is jack or it suddent death: then instant kill
            if(((ncard == "Jack" or p_sudden_death) and turn == False) or ((pcard == "Jack" or p_sudden_death) and turn == True) ):
                plives -= 5

            # Remove 2 lives if player shoots themself and has a King card
            elif(pcard == "King" and turn == True):
                plives -= 2

            # Otherwise remove 1 life, as usual
            else:
                plives -= 1

            # Announce amount of lives
            if(plives > 1):
                print(f"You have {plives} lives left.")

            
            elif(plives == 1):
                print(f"You have {plives} life left.")
            
            # Remove king card and announce the lost of their card
            if(turn == True and pcard == "King"):
                pcard = None
                time.sleep(1)
                print("You lost your King card.")
                
        # If player has a queen card then lives wont be subtracted
        else:
            time.sleep(1.5)
            print("But nothing happened.")
            pcard = None
            time.sleep(1)
            print("You lost your Queen card.")
            
            
def debt_checker():
    """
    If either user is more than 50 in debt, make it so that any shot toward them kills them instantly
    If either npc is more than 50 in debt, make it so that any shot toward them kills them instantly
    """
    
    global p_sudden_death
    global n_sudden_death

    # If player is more than 50 in debt
    if(pdebt < -51):

        # Announce bankruptcy
        time.sleep(1)
        print("You are bankrupt.")
        time.sleep(1)

        # Any shot towards them kills them instantly
        p_sudden_death = True

    # If player is more than 50 in debt
    if(ndebt < -51):

        # Any shot towards them kills them instantly
        n_sudden_death = True

def variable_reset():
    """
    What this function does:
    
    Resets the User's choice of who to point the gun at
    Resets the number picked
    Resets the amount of dice in machine
    Resets the NPC's choice of who to point the gun at
    """

    global point 
    global num_picked 
    global dice_amount
    global npoint

    point = None
    num_picked = None
    dice_amount = 1
    npoint = None


def death_checker():
    """
    Checks if someone has less than 1 life. If so, end game.
    """
    
    # User's death
    if(plives < 1):
        time.sleep(2)
        # Display the message box
        tk.messagebox.showerror("Error.", "You lost.")
        # Destroy the hidden root window after the message box is closed
        root.destroy()

    # NPC death
    elif(nlives < 1):
        time.sleep(2)
        print("You win.")
        time.sleep(3)
        quit()


"""
                                                                                        Game
"""


"""
Introduction
"""
# Asks player if they're playing
playing = input("Would you like to play a game? (Y/N) ").lower().strip("!,. ?")
time.sleep(1)



# If playing
if(playing == "y"):
    
    # Asks if player wants to hear rules
    rules = input("Would you like to hear the rules? (Y/N) ").lower().strip("!,. ?")

    if(rules == "y"):
        time.sleep(2)
        print("We each get a turn of holding the gun. You go first.")
        time.sleep(2)
        print("You can point it at either me, the opponent, or yourself")
        time.sleep(3)
        print("You will be asked to pick a number from 1-6 and afterwards a machine will roll a dice, or multiple depending on the amount inside.")
        time.sleep(5)
        print("If your number matches the number on the dice, the gun goes off.")
        time.sleep(4)
        print("We all have 5 lives, and so, if you point it at me, and it goes off, I will lose a life.")
        time.sleep(4)
        print("If you point it at yourself, and the gun goes off, you will lose a life.")
        time.sleep(3)
        print("There is still some strategy at pointing the gun at yourself, however.")
        time.sleep(3)
        print("If you point the gun at yourself and the gun doesn't go off, you get to go again, only this time one more dice is added to the machine.")
        time.sleep(6)
        print("This will increase your chances of the gun going off next round and you can stack it.")
        time.sleep(3)
        print("That is the only time you will get to go again, otherwise, after using the gun, you will have to give the gun to the opponent")
        time.sleep(6)
        print("Let's talk about the cards.")
        time.sleep(2)
        print("After you and I have had our turn, we will be asked if we want to shuffle the cards and replace our old ones. Both parties must agree in order for the shuffling to commence")
        time.sleep(8)
        print("If neither you and I have a card, we will be forced to draw one.")
        time.sleep(3)
        print("Number cards are generally useless, they add debt to our balance depending on the number they have.")
        time.sleep(3)
        print("And if, for example, you are over 50 in debt, any SUCCESSFUL shot to you will be an insta-kill, and you will lose the game instantly, regardless of the amount of lives.")
        time.sleep(8)
        print("So, be weary of the amount of debt you have.")
        time.sleep(2)
        print("All face cards adds 10 to your debt.")
        time.sleep(2)
        print("If you get a Queen card, you will get an extra life up until you have been shot once.")
        time.sleep(4)
        print("If you get a King card, anytime you point the gun at yourself and it doesnt go off, 3 dice are added instead of 1.")
        time.sleep(6)
        print("However, if it does go off while you point it at yourself, you will lose your card and lose 2 lives instead of 1.")
        time.sleep(6)
        print("It's high risk, high reward.")
        time.sleep(2)
        print("If you get an A card, you will start of with 5 in debt.")
        time.sleep(3)
        print("But afterward, the amount of debt you get increases. First 5 is added, then 10, then 20, then 40.")
        time.sleep(5)
        print("So, try to get rid of your A card as soon as possible.")
        time.sleep(2)
        print("Now, most importantly of all, is the Jack card.")
        time.sleep(2)
        print("If you receive a Jack, any SUCCESSFUL shot towards you or the opponent will be insta-kill, regardless of lives. This is called a Jackpot.")
        time.sleep(7)
        print("You can call Pot after the card shuffling if you think that your opponent has a Jack card.")
        time.sleep(5)
        print("If they do, and you called pot, they lose a life and their card.")
        time.sleep(2)
        print("Othwerwise, you will lose a life.")
        time.sleep(5)
        print("Don't underestimate me, I've been programmed to think more critically, and so, you can get an advantage if you understand my thinking patterns.")
        time.sleep(6)
        print("Now that we have that out of the way, let's play.")
        on == True
              
    # If player says no or anything else
    else:

        # Confirmation text
        time.sleep(2)
        print("I will just continue with the game")

        # Game start = True
        on = True

        # Game loop
        while on == True:





            
            """
            ---------------------------------Player's Turn------------------------------------------
            """

            # Player turn loop
            while turn == True:
                # Who the player is pointing at (Either opponent or self)
                time.sleep(2)
                point = input("Would you like to point at (OPP) or (SELF)? ").lower().strip("!,. ?`-=[]'")
                if(point != "opp" and point != "self"):
                    time.sleep(2)
                    print("...")
                    time.sleep(5)
                    print("I'll assume you are pointing at the opponent")
                    time.sleep(1)

                # Asks player for an input
                time.sleep(1)
                num_picked = int(input("Please pick an integer from 1-6: ").strip("!,. ?`-=[]'"))
                if(num_picked > 6 or num_picked < 1):
                    time.sleep(2)
                    print("...")
                    time.sleep(5)
                    print("Your number is now 6.")
                    time.sleep(1)
                    num_picked = 6
                    
                # Wait
                time.sleep(1.5)
                print("A machine rolls the dice.")

                time.sleep(1.5)
                print("...")
                
                # Calculates if the player's number matches the dice number
                # and manages live count based on previous task
                t = turn_manager(gun_result(num_picked), pcard)

                # Next turn
                if(t == "next"):
                    variable_reset()
                    death_checker()
                    turn = False

                # Go again
                elif(t == "again"):
                    pass







            """
            ---------------------------------NPC's Turn------------------------------------------
            """

            # NPC turn loop
            while turn == False:

                """
                NPC'S AI. Decision making based on its situation.
                """
                
                # If card is Jack, NPC wont shoot
                if(ncard == "Jack"):
                    npoint = 1

                # If sudden death is true, then only aim for player
                elif(n_sudden_death == True):
                    npoint = 1
                
                # If more than 5 dices in the machine, go for user
                elif(dice_amount > 5):
                    npoint = 1

                # If npc has less than 2 lives, go for user only
                elif(nlives < 2):
                    npoint = 1
                
                # If card is King and there is less than 2 dice in the machine, go for self
                elif(dice_amount < 2 and ncard == "King"):
                    npoint = 0

                # If card is King and there are more than 2 dice in the machine, go for user
                elif(dice_amount > 2 and ncard == "King"):
                    npoint = 1
                # Else, go for self
                else:
                    npoint = coin_flip(npoint)
                
                # Dialogue
                time.sleep(1.5)

                # Dialogue -- Self
                if(npoint == 0):      
                    print("I point the gun at myself")
                    time.sleep(1)

                # Dialogue -- User
                elif(npoint == 1):
                    print("I point the gun at you")
                    time.sleep(1)

                # Number picker for NPC's num of choice
                num_picked = chance(num_picked)
                
                
                # Wait
                time.sleep(1.5)
                print("A machine rolls the dice.")
                time.sleep(1.5)
                print("...")

                # Calculates if the player's number matches the dice number
                # and manages live count based on previous task
                t = turn_manager(gun_result(num_picked), ncard)
                
                # Next turn
                if(t == "next"):
                    variable_reset()
                    death_checker()
                    turn = None

                # Go again
                elif(t == "again"):
                    pass
                
            """
            ---------------------------------Card Shuffling-------------------------------------
            """
            while turn == None:
                time.sleep(3)

                # If neither the player and npc has a card, force them to draw
                if(pcard == 0 and ncard == 0):
                    # Intro
                    print("A machine gives you a card")
                    pshuffle = "y"

                # Otherwise, game needs both parties' approval to shuffle the cards
                else:
                    # Asks player if they want to shuffle the cards
                    pshuffle = input("Would you like to shuffle the cards? Both parties must agree. (Y/N) ").lower().strip("!,. ?`")

                # NPC decides whether or not to shuffle the cards.
                nshuffle = npc_card_decide(None)

                # Shuffles cards and asks for pot
                pot = card_shuffle_and_pot(None)

                # Pot checker
                pot_checker()

                # Checks if one is dead yet
                death_checker()

                # Updates the debt of both parties
                pdebt = debt_manager(pcard, pdebt, "user")
                ndebt = debt_manager(ncard, ndebt, "npc")

                # Checks the debt
                debt_checker()

                # Announces debt to player
                print(f"Your debt is: {pdebt}")
                
                # Player's turn
                turn = True
            


# Not playing
elif(playing == "n"):
    time.sleep(3)
    print(".", end="")
    time.sleep(1.5)
    print(".", end ="")
    time.sleep(1.5)
    print(".")
    time.sleep(1)
    print("Goodbye.")
    time.sleep(1)
    quit()
