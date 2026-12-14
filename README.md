FILE HANDLING – RENAME

Theory:

Rename is a file handling operation in Python used to change the name of an existing file. It is performed using the "rename()" function from the "os" module. It takes two arguments: the old file name and the new file name. It helps to organize and manage files easily.

Functions Used:

1. import os – Imports the OS module.
2. os.rename() – Changes the existing file name.
3. Old File Name – Specifies the current file name.
4. New File Name – Specifies the new file name.
5. print() – Displays the output message.

Syntax:

"os.rename("old.txt", "new.txt")"

Program:

import os

os.rename("old.txt", "new.txt")

print("File renamed successfully")

Output:

File renamed successfully

Result:

Thus, the Python program to rename an existing file was executed successfully.
