# proje
Section 1 — Command Description
my tool runs like a loop taking the process argument and depending on what it is, gives a list of current directory, gives a list of what is inside another folder, reads what the file if it is in the current directory, and lastly gives an error message if the user puts anything other than what is in the current directory.

To run it, first put "node .codio" into the terminal which will give the list of the folder and files in the current directory. Then from there the user can put "node .codio .guides" which will give a list of the folders inside it. "node .codio .README.md" or "node .codio .codio" will read out what is in those files. If the user insert something that isn't in the list, an error message telling the user that what they wrote isn't in the list.

It is a single command with extra feature such a read file.

Section 2 — AI‑Assisted Programming
Explain:

I asked AI what does fs.readdirSync does, what does fs.readFileSync does, what does cat command do, what does ls command do, suggest 2 test scenarios, identify edge cases.

AI help with the explanation so I can understand where I have an idea what it will do in my code if I want to use it and AI helped with edge cases like if a user put in a file of folder in the process argument #2 that doesn't exist in the directory.

I had to think indepentmently for adding an if else statement so that if the user was to put in a file name it would read it and not read as a directory. I also use lab 2 as help with my for loop to list out the names of what was in the current directory.

Other than going on to discuss fs.readdir unprovoked after it gave a brief explanation about fs.readdirSync, there was nothing else wrong.
