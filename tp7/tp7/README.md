# TP 7 — La carte de campus (CarteCampus)

Auteur : Mahaman Sani Habou Nabil — matricule 2504065
Module : POO en C++ moderne — Chapitre 7

## Construire et lancer
    cmake -S . -B build
    cmake --build build
    ./build/tp7

## Message de commit
    git add .
    git commit -m "Ajouter la classe CarteCampus (TP 7)"

## Réponses aux questions de conception
1. Invariants : numéro et matricule non vides ; solde >= 0 ; solde = recharges - paiements
   de l'historique ; dernier soldeApres de l'historique = solde courant.
2. Un solde insuffisant est une situation normale : l'appelant doit la traiter, d'où un bool
   [[nodiscard]]. Un montant négatif ou une carte bloquée révèlent une erreur de l'appelant :
   une exception ne peut pas être ignorée.
3. setSolde permettrait un solde négatif et désynchroniserait solde et historique : il romprait
   deux invariants. Le solde ne change que par recharger et payer.
4. Une struct : une opération est un simple enregistrement sans invariant propre ; c'est
   CarteCampus qui garantit la cohérence (historique() est en lecture seule).
