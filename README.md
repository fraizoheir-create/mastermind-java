# Mastermind - Jeu en Java (POO)

Ceci est une implémentation du jeu classique **Mastermind** réalisée en Java dans le cadre d'un TP d'Initiation à la Programmation Orientée Objet.

## Description du projet
Le jeu oppose deux rôles :
- **Le Codemaker** : Définit un code secret de 4 chiffres (entre 1 et 6, sans doublons).
- **Le Codebreaker** : Doit deviner le code en 8 tentatives maximum.

À chaque tour, le programme indique au joueur :
- Le nombre de chiffres **bien placés** (bonnes positions).
- Le nombre de chiffres **mal placés** (présents dans le code mais à la mauvaise place).

## Fonctionnalités
- **Classe Board** : Gère la logique du plateau, la vérification du code et l'historique des tours.
- **Classe Game** : Gère l'interaction avec l'utilisateur via la console.
- **Vérification d'algorithme** : Comparaison précise entre la solution et la proposition du joueur.
- **Historique** : Affichage de tous les tours précédents pour aider le joueur dans sa réflexion.

## Technologies utilisées
- **Langage** : Java
- **Concept** : Programmation Orientée Objet (Encapsulation, Tableaux, Boucles)

## Comment lancer le jeu
1. Clonez ce dépôt ou téléchargez les fichiers `.java`.
2. Compilez les fichiers dans votre terminal ou IDE préféré (Eclipse, IntelliJ, VS Code) :
   ```bash
   javac *.java
