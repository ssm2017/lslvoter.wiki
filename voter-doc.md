# How to get help ? #
You can use the "help" command by chat using : /42 help

This action will display : 

    ===================
    Help
    ===================
    /42 help
    Displays this help message
    ------------------------
    /42 my
    Displays my personnal infos (uuid, name, code, vote)
    ------------------------
    /42 vote:<Chat vote code>
    Allows you to vote using the command line instead of touching the object
    ------------------------

# How to get personnal infos ? #
You can get your personnal infos using : /42 my

This action will display something like this : 

    ==========================
    My infos
    ==========================
    Avatar infos
    --------------------------
    My key is : b8ed378b-c42b-49ac-9df9-61dabcd17de7
    My name is : ssm2017 Binder
    --------------------------
    Chat vote infos
    --------------------------
    Vote Yes by chat :
    /42 vote:2wtt

    Vote No by chat :
    /42 vote:5h8r

    Vote Abstention by chat :
    /42 vote:prha
    --------------------------
    Vote infos
    --------------------------
    My code is : sg7r
    My vote is : 
    --------------------------

## Explanations ##
You can see 3 paragraphs : "Avatar infos", "Chat vote infos" and "Vote infos".

### Avatar infos ###
Here you can confirm that the script is using your uuid and your name.

### Chat vote infos ###
Here are the code you can use to vote by chat instead of touching the object.

In this example, if i would like to vote "Yes", i can copy/paste the line : 
    /42 vote:2wtt
in the chat and press enter.

### Vote infos ###
This part is showing the actual vote status.

#### My code ####
Every voter has a randomly generated code for every vote. (if the owner of the script is reseting the script to begin another vote, the code will change).

This code is made to confirm our vote. Nobody else (even the owner of the script) can not know your code.

This code is representing you. At the end of the vote, the script will display all the votes with codes so you can confirm your vote like : 

    sg7r : Abstention

# Notes #

  We can vote by touching the object's buttons or by chat.

  Only one person can vote or get infos at a time. When someone is getting infos or voting, the script will lock the objects until it is ready again by displaying "Vote ready" in the chat.

  We can vote and re-vote until the owner has sent the "stop" command.

# Delegations #
The person who owns delegations can vote by touch or chat for him/herself but needs to vote by chat for delegations.

The text displayed in the "my" command is completed with delegation votes infos.

    ==========================
    My infos
    ==========================
    Avatar infos
    --------------------------
    My key is : b8ed378b-c42b-49ac-9df9-61dabcd17de7
    My name is : ssm2017 Binder
    --------------------------
    Chat vote infos
    --------------------------
    Vote Yes by chat :
    /42 vote:2wtt

    Vote No by chat :
    /42 vote:5h8r

    Vote Abstention by chat :
    /42 vote:prha
    --------------------------
    Vote infos
    --------------------------
    My code is : sg7r
    My vote is : 
    --------------------------

    ==========================
    Delegations
    ==========================
    ssmtest = ezr9
    --------------------------
    Vote Yes by chat for ssmtest :
    /42 vote:nwih

    Vote No by chat for ssmtest :
    /42 vote:a7df

    Vote Abstention by chat for ssmtest :
    /42 vote:ytkw
    --------------------------
    ssmtest2 = gu68
    --------------------------
    Vote Yes by chat for ssmtest2 :
    /42 vote:8u26

    Vote No by chat for ssmtest2 :
    /42 vote:2zyj

    Vote Abstention by chat for ssmtest2 :
    /42 vote:3wp9
    --------------------------