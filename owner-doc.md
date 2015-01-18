# Installation #
- create 4 objects (main object + 3 buttons)
- link the objects and put the main object as root
- add the script inside the main object (and change the "Listen_channel" if needed)
- create a notecard called "voters" and fill it as described below
- add the notecard to the main object (with the script)

## Translations ##
The script contains all the strings as variables at the begin of the script.
There are some other languages files available.
To translate the script, just take the variables in the language file and replace the same lines located in the original script.
For example, if you want to translate to french, use the strings contained in the file "fr_FR.txt".

# Notecard syntax #
The notecard can contain comments (lines beginning with # will not be read by the script).
Add one voter par line following the syntax : 
name=uuid

Example : 

    Test User1=00000000-0000-0000-0000-000000000001
    Test User2=00000000-0000-0000-0000-000000000002

## Delegates ##
Someone can delegate someone else to vote for him/her.
To add a delegation to the notecard, add it at the end of the line and separate it with a +

Example : 

    Test User1=00000000-0000-0000-0000-000000000001+Test User3=00000000-0000-0000-0000-000000000002
    Test User2=00000000-0000-0000-0000-000000000002

In this last example, the user "Test User3" has given his vote power to "Test User1"

# Run #
The vote flow is as follows : 

1. reset the script (/42 reset)
2. add a name to the vote (the question that is asked) (/42 name:Do you agree ?)
3. touch the object to begin the vote
4. use "infos" if needed to see if everybody has voted (/42 infos)
5. stop the vote and read the results (/42 stop)
6. reset the script to make another vote (/42 reset)
