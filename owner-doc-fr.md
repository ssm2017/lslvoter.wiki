# Installation #
- créer 4 objets (objet principal + 3 boutons)
- lier les objets et rendre l'objet principal en tant que root
- ajouter le script dans l'objet principal (et changer le "Listen_channel" si besoin)
- créer une notecard appellée "voters" et remplissez la comme décrit plus bas
- ajouter la notecard dans l'objet principal (avec le script)

## Traductions ##
Le script contient toutes les chaines de caracteres sous forme de variables au début du script.
Il y a d'autres fichiers de language disponibles.
Pour traduire le script, prendre simplement les variables dans le fichier de langue et remplacer les mêmes lignes qui se trouvent dans le script original.
Par exemple, si vous voulez traduire en francais, utilisez les phrases contenues dans le fichier "fr_FR.txt".

# Syntaxe de la notecard #
La notecard peut contenir des commentaires (les lignes commençant avec # ne seront pas lues par le script).
Ajouter un votant par ligne en suivant la syntaxe suivante : 
name=uuid

Exemple : 

    Test User1=00000000-0000-0000-0000-000000000001
    Test User2=00000000-0000-0000-0000-000000000002

## Delegations ##
Quelqu'un peut déléguer une autre personne afin de voter pour lui/elle.
Pour ajouter une delegation dans la notecard, l'ajouter à la fin de la ligne et la séparer par un +

Exemple : 

    Test User1=00000000-0000-0000-0000-000000000001+Test User3=00000000-0000-0000-0000-000000000002
    Test User2=00000000-0000-0000-0000-000000000002

Dans ce dernier exemple, l'utilisateur "Test User3" a donné son pouvoir de vote à "Test User1"

# Exécution #
La procédure de vote se déroule comme suit : 

1. reset du script (/42 reset)
2. ajout du nom au vote (la question qui est posée) (/42 name:Acceptez vous ?)
3. toucher l'objet pour commencer le vote
4. utiliser "infos" si besoin pour voir si tout le monde a voté (/42 infos)
5. stopper le vote et lire les résultats (/42 stop)
6. reset du script pour faire un autre vote (/42 reset)
