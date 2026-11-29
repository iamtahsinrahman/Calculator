# Calculator# ==================================
#       PYTHON CALCULATOR
#       Project 01 - Beginner
# ==================================

def calculator():

    print("\n==============================")
    print("       PYTHON CALCULATOR")
    print("==============================")

    while True:

        print("\nSelect an Operation:")
        print("1. Addition (+)")
        print("2. Subtraction (-)")
        print("3. Multiplication (*)")
        print("4. Division (/)")
        print("5. Modulus (%)")
        print("6. Exit")

        choice = input("\nEnter your choice (1-6): ")

        # Exit Calculator
        if choice == "6":
            print("\nThank you for using Calculator!")
            break

        # Check valid choice
        if choice not in ["1", "2", "3", "4", "5"]:
            print("\nInvalid Choice! Try Again.")
            continue

        # Take Numbers
        try:
            num1 = float(input("Enter First Number: "))
            num2 = float(input("Enter Second Number: "))

        except ValueError:
            print("\nError: Please enter valid numbers!")
            continue

        # Mathematical Operations
        if choice == "1":
            result = num1 + num2
            operation = "Addition"

        elif choice == "2":
            result = num1 - num2
            operation = "Subtraction"

        elif choice == "3":
            result = num1 * num2
            operation = "Multiplication"

        elif choice == "4":

            if num2 == 0:
                print("\nError: Cannot divide by zero!")
                continue

            result = num1 / num2
            operation = "Division"

        elif choice == "5":

            if num2 == 0:
                print("\nError: Cannot divide by zero!")
                continue

            result = num1 % num2
            operation = "Modulus"

        # Display Result
        print("\n------------------------------")
        print("Operation:", operation)
        print("Result:", result)
        print("------------------------------")


# Run Calculator
calculator()
