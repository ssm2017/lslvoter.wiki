# Comment obtenir de l'aide ? #
Vous pouvez utiliser la commande "help" en utilisant le chat : /42 help

Cette action va afficher : 

    ===================
    Aide
    ===================
    /42 help
    Affiche ce message d'aide
    ------------------------
    /42 my
    Affiche mes informations personnelles (uuid, nom, code, vote)
    ------------------------
    /42 vote:<Chat vote code>
    Vous permet de voter en utilisant la ligne de commande au lieu de toucher l'objet
    ------------------------

# Comment obtenir ses informations personnelles ? #
Vous pouvez obtenir vos infos personnelles en utilisant : /42 my

Cette action affichera quelque chose comme ceci : 

    ==========================
    Mes infos
    ==========================
    Avatar infos
    --------------------------
    Ma clef est : b8ed378b-c42b-49ac-9df9-61dabcd17de7
    Mon nom est : ssm2017 Binder
    --------------------------
    Chat vote infos
    --------------------------
    Voter Oui par chat :
    /42 vote:2wtt

    Voter Non par chat :
    /42 vote:5h8r

    Voter Abstention par chat :
    /42 vote:prha
    --------------------------
    Vote infos
    --------------------------
    Mon code est : sg7r
    Mon vote : 
    --------------------------

## Explications ##
Vous pouvez voir 3 paragraphes : "Avatar infos", "Chat vote infos" et "Vote infos".

### Avatar infos ###
Içi vous pouvez confirmer que le script utilise bien votre uuid et votre nom.

### Chat vote infos ###
Içi se trouvent les codes que vous pouvez utiliser pour voter par le chat plutot que de toucher l'objet.

Dans cet exemple, si j'aimerais voter "Oui", je peux faire un copier/coller la ligne : 
    /42 vote:2wtt
dans le chat et presser entrée.

### Vote infos ###
Cette partie montre l'état actuel du vote.

#### Mon code ####
Chaque votant possède un code généré aléatoirement pour chaque vote. (si le owner du script resette le script pour commencer un autre vote, le code changera).

Ce code est fait pour confirmer votre vote. Personne d'autre (même le owner du script) ne peut connaitre votre code.

Ce code vous représente. A la fin du vote, le script affichera tous les votes avec les codes donc vous pouvez confirmer votre vote comme : 

    sg7r : Abstention

# Notes #

  Nous pouvons voter en touchant les boutons de l'objet.

  Une seule personne peut voter ou obtenir des infos à la fois. Quand quelqu'un demande des infos ou vote, le script verrouille les objets jusqu'à ce qu'il soit de nouveau prêt en affichant "Vote prêt" dans le chat.

  Nous pouvons voter et re-voter jusqu'à ce que le owner envoie la commande "stop".

# Delegations #
Les personnes qui possèdent des mandats peuvent voter par le toucher ou le chat pour eux même mais doivent voter par chat pour les mandats.

Le texte affiché dans la commande "my" est complété avec les informations de délégation.

    ==========================
    Mes infos
    ==========================
    Avatar infos
    --------------------------
    Ma clef est : b8ed378b-c42b-49ac-9df9-61dabcd17de7
    My nom est : ssm2017 Binder
    --------------------------
    Chat vote infos
    --------------------------
    Voter Oui par chat :
    /42 vote:2wtt

    Voter Non par chat :
    /42 vote:5h8r

    Voter Abstention par chat :
    /42 vote:prha
    --------------------------
    Vote infos
    --------------------------
    Mon code est : sg7r
    Mon vote : 
    --------------------------

    ==========================
    Delegations
    ==========================
    ssmtest = ezr9
    --------------------------
    Voter Oui par chat pour ssmtest :
    /42 vote:nwih

    Voter Non par chat pour ssmtest :
    /42 vote:a7df

    Voter Abstention par chat pour ssmtest :
    /42 vote:ytkw
    --------------------------
    ssmtest2 = gu68
    --------------------------
    Voter Oui par chat pour ssmtest2 :
    /42 vote:8u26

    Voter Non par chat pour ssmtest2 :
    /42 vote:2zyj

    Voter Abstention par chat pour ssmtest2 :
    /42 vote:3wp9
    --------------------------