# CDMU2313 Basic Programming Assignment 2 - Library Book Loan System

Student Name: Tan Dong
Student ID: 2507-1673
Course: Diploma in Digital Creative Content
Course Leader: MOHD FAIZ BIN ALIAS

# How to Run

1. Make sure books.txt is in the same folder as the Python program
2. Run library_system_2507-1673.py
3. Choose an option from 1 to 6 in the menu
4. Select option 6 after you have completed to save the changes and exit the program

# The Five Functions

1. search_book()
Searches for a book using Book ID.The terminal will ignores uppercase and lowercase differences.
Returns the book's index if found or -1 if the book does not exist

2. borrow_book()
Checks whether the book exists and is available. If the book does not exist or is already borrowed,
the terminal will display an error message. If successful, it will changes the status to "Borrowed"

3. return_book()
Checks whether the book exists and is currently borrowed. If the book is already available or does not exist,
ths terminal will display an error message.
If successful, it will display "All done! You have successfully returned the book:", books[position][1], "by", books[position][2] 
and changes the status to "Available"

4. save_books()
When user chooses 6, the termianl will saves all book records, including their updated borrowing status into the specified text file using
comma-separated values. The file is properly closed after writing

5. main()
Loads the book records and repeatedly displays the main menu. It handles user selections form 1-6 and continues running until the user
chooses 6 to save the data and exit

# Book Data Format
Each book record contains four fields:
Book ID, tittle, Author, Status

# Book Status
Available- The book can be borrowed
Borrowed- The book is currently on loan