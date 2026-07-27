# Decodelabs_Expense-Tracker
"""
Project 2: Expense Tracker
DecodeLabs - Python Programming Industrial Training Kit
"""


def main():
    # --- Initialization (state lives OUTSIDE the loop) ---
    total = 0
    count = 0

    print("=== Expense Tracker ===")
    print("Enter an expense amount to add it to your total.")
    print("Type 'quit' at any time to stop and see your final total.\n")

    # --- The Logic Skeleton: continuous audit loop ---
    while True:
        user_input = input("Enter expense amount (or 'quit' to stop): ").strip()

        # --- The Kill Switch: sentinel value check ---
        if user_input.lower() == "quit":
            break

        # --- The Gatekeeper + Defensive Coding ---
        try:
            expense = float(user_input)
        except ValueError:
            print("Invalid input. Please enter a numeric value or 'quit'.\n")
            continue

        if expense < 0:
            print("Expense cannot be negative. Please try again.\n")
            continue

        # --- The Accumulator Pattern ---
        total += expense
        count += 1
        print(f"Added: {expense:.2f} | Running Total: {total:.2f}\n")

    # --- Phase 3: Output ---
    print("\n--- Summary ---")
    print(f"Transactions recorded: {count}")
    print(f"FINAL TOTAL SPENT: {total:.2f}")


if __name__ == "__main__":
    main()
