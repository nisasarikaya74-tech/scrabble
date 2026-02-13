Une implémentation complète et interactive du jeu de Scrabble en Python. Ce projet permet de simuler des parties réelles avec une gestion dynamique des scores et une intelligence artificielle.

Description:
Ce projet recrée l'expérience fidèle du Scrabble original. Il gère :

La validation des mots via le dictionnaire officiel Littré.

Le plateau dynamique avec toutes les cases bonus (Lettre/Mot Double et Triple).

Une IA intégrée capable d'analyser le plateau pour proposer les meilleurs coups.

Double interface : Choisissez entre une interface graphique (GUI) avec tkinter ou un mode console (CLI).

Pré-requis:
Python 3.8+

Tkinter (inclus par défaut avec la plupart des installations Python).

Fichiers de données : Le programme nécessite les fichiers lettres.txt et littre.txt à la racine du dossier.

Guide d'installation:
Cloner le dépôt :

https://github.com/votre-utilisateur/scrabble-python.git

Lancement du jeu :
Exécutez simplement le fichier principal :
python projetscrabble_sarikaya.py
Si vous êtes sur Linux et que l'interface ne s'affiche pas, installez Tkinter via : sudo apt-get install python3-tk.
Guide d'utilisation
Configuration

Au lancement, le terminal vous guidera pour configurer la partie :

Mode : G pour Graphique ou T pour Texte.

Joueurs : Définissez le nombre de joueurs et leur nature (H pour Humain, IA pour l'ordinateur).

Méthodes et fonctionnement technique

init_bonus() : Initialise la grille de 15x15 avec les multiplicateurs.

tour_joueur_graphique() : Gère l'interaction par clic sur le plateau et la saisie de mots.

calcul_points() : Analyse le placement et applique les bonus de cases de manière récursive.

IA : L'algorithme scanne les combinaisons possibles à partir du dictionnaire pour maximiser son score.
