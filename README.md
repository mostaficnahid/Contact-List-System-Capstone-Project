Contact List System (C Language)

A simple and efficient console-based application for managing personal and professional contacts, built entirely in the C programming language. This project serves as a capstone to demonstrate strong foundational skills in programming, data structures, and file handling.

Table of Contents

Project Overview

Key Features

Technologies & Core Concepts

System Requirements

How to Compile and Run

How to Use the System

File Structure

Potential Future Enhancements

Author

Project Overview

This Contact List System is a command-line interface (CLI) application that allows users to perform standard CRUD (Create, Read, Update, Delete) operations on contact records. It provides a straightforward, menu-driven interface for easy management of contacts. All data is stored persistently in a local binary file (contacts.dat), ensuring that information is saved between program sessions. This project showcases the practical application of C for building functional, data-oriented programs without external dependencies.

Key Features

Add New Contact: Create a new record by entering the contact's name, phone number, and email address.

View All Contacts: Display a complete, formatted list of all contacts stored in the system.

Search for a Contact: Quickly find a specific contact by searching for their name.

Update Contact Information: Modify the details of an existing contact record.

Delete a Contact: Remove a contact record permanently from the system.

Persistent Data Storage: All records are saved to a file, so data is not lost when the program closes.

Technologies & Core Concepts

Programming Language: C (Standard C99)

Compiler: GCC (GNU Compiler Collection) or any standard C compiler.

Core C Concepts Implemented:

File I/O: Persistent data storage using fopen, fread, fwrite, fclose on a binary file (contacts.dat).

Data Structures: Use of struct to model contact records.

Pointers & Memory Management: Efficient data handling and manipulation using pointers.

Modular Programming: Functions for each distinct operation (e.g., add_contact(), delete_contact()).

Standard Libraries: stdio.h, stdlib.h, string.h.

System Requirements

To compile and execute this project, you need a C compiler installed on your machine.

Linux: GCC is typically pre-installed. If not, install it with sudo apt-get install gcc.

macOS: Install Xcode Command Line Tools via xcode-select --install.

Windows: Install a C compiler environment like MinGW or use an IDE such as Visual Studio or Code::Blocks.

How to Compile and Run

Get the Source Code:
Download or clone the project files to your local system.

Navigate to the Project Directory:
Open your terminal or command prompt and use the cd command to enter the project folder.

cd /path/to/Contact-List-System


Compile the Code:
Use the gcc compiler to create an executable file from the source code.

gcc main.c -o contacts


(If your main source file has a different name, replace main.c.)

Run the Application:
Execute the compiled program to start the management system.

On Linux/macOS:

./contacts


On Windows:

contacts.exe


How to Use the System

After running the application, you will be presented with the main menu.

=======================================
      CONTACT LIST SYSTEM
=======================================
[1] Add New Contact
[2] List All Contacts
[3] Search for a Contact
[4] Update a Contact
[5] Delete a Contact
[0] Exit System
=======================================
Enter your choice: 


Type the number corresponding to the desired menu option and press Enter.

Follow the on-screen instructions to input data.

The system will provide feedback confirming the success or failure of each operation.

File Structure

The project maintains a clean and simple file structure:

.
├── main.c              # Primary C source code containing all the program logic.
├── contacts.dat        # Binary file for storing contact records (created automatically).
└── README.md           # This documentation file.


Potential Future Enhancements

This project can be expanded with several advanced features:

Data Validation: Add more robust validation for user inputs, such as checking for valid email formats.

Group Contacts: Add a 'group' field (e.g., "Family," "Work") to categorize contacts.

Sorting: Implement functionality to sort the contact list alphabetically by name.

Code Modularity: Refactor the code into separate header (.h) and source (.c) files for better organization.

GUI: Develop a simple graphical user interface using a library like GTK for a more user-friendly experience.

Author

Your Name: Mostafic Yellahy Nahid

GitHub:(https://github.com/mostaficnahid)

LinkedIn: [Mostafic Yellahy Nahid](https://www.linkedin.com/in/mostafic-yellahy-nahid-46a0202b5/)
