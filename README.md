import random

def play_game():
    choices = ["rock", "paper", "scissors"]
    user_score = 0
    computer_score = 0

    while True:
        # User input
        user_choice = input("Enter rock, paper, or scissors: ").lower()
        if user_choice not in choices:
            print("Invalid choice. Try again.")
            continue

        # Computer selection
        computer_choice = random.choice(choices)
        print(f"You chose {user_choice}, computer chose {computer_choice}.")

        # Game logic
        if user_choice == computer_choice:
            print("It's a tie!")
        elif (user_choice == "rock" and computer_choice == "scissors") or \
             (user_choice == "scissors" and computer_choice == "paper") or \
             (user_choice == "paper" and computer_choice == "rock"):
            print("You win this round!")
            user_score += 1
        else:
            print("Computer wins this round!")
            computer_score += 1

        # Display scores
        print(f"Score -> You: {user_score}, Computer: {computer_score}")

        # Replay option
        play_again = input("Do you want to play again? (yes/no): ").lower()
        if play_again != "yes":
            print("Final Score -> You:", user_score, "Computer:", computer_score)
            print("Thanks for playing!")
            break

# Run the game
play_game()
# rock-paper-scissors-game
