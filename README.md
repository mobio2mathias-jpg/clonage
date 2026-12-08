
# Projet Clonage

## Description
Ce projet est réalisé dans le cadre de mon apprentissage de Git et GitHub.

## Objectif
Apprendre à :
- Créer un dépôt GitHub.
- Cloner un dépôt.
- Ajouter des fichiers.
- Effectuer des commits.
- Envoyer du code sur GitHub.

## Technologies utilisées
- Git
- GitHub
- HTML
- CSS

## Installation
D'abord quand vous venez de crée un dossier sur ordinateur et vous voulez l'utiliser pour le synchroniser a votre github
    1- Créer un depot sur github ( Donner lui le nom que vous voulez )
    2- Ouvrez le dossier créer sur votre ordinateur avec le terminale (Un dossier que vous aurez créer auparavant par exemple dossier "apprendre")
    3- Ensuit initialise le en depot github locale avec : (git init)
    4- Ensuite lier ce depot locale avec votre depot github en ajoutant le liens HTTPS du depot github que vous avez créer en 1 avec cette commande ( git remote origin (le lien github)). Pour verifier la liaison vous pouvez taper cette commande (git remote -v) vous verez votre liens si vous avez bien fait 
    5- Ensuite faite (git add .) pour preparer tout les fichiers ou dossiers contenue dans le dossier "apprendre" pour la sauvegarde sur github
    6- Ensuite créer le commit avec cette commande (git commit -m "Nom du commit")
    7- Ensuite fait (git branch -M main) tu renomme ta branche actuelle en main (pas convention tout les autres le font mais cette etape n'est pas obligatoire)
    8- En fin vous envoyer tout tout vos fichiers ou dossiers contenir dans le dossier "apprendre" avec cette commande (git push -u origin main) la tout les dossiers sont envoyer dans votre depot github que vous créer en 1 

    LA VOUS VENEZ POUR LA PREMIERE FOIS DE SAUVEGARDER UN DOSSIER OU FICHIERS SUR GITHUB MAINTENANT POUR LES AUTRES DEUX OU TROIS ETAPES SUFFISE 
        1- Preparer les dossiers ou fichiers a sauvegarder (git add .) pour un fichier ou dossier specfique que vous avez modifier et que vous voulez sauvergarder mettre le nom du fichier ou dossier après le git add (git add index.html ou git add image)
        2- Créer le commit ( git commit -m"deuxieme sauvegarde")
        3- Envoyer la sauvegarde sur github ( git push) cette etape necessite une connexion internet 


Si vous avez créer le depot sur github et que vous voulez cloner le depot ou fichier sur votre pc voici :
Cloner le projet avec :
```bash
git clone https://github.com/TON-PSEUDO/clonage.git
```

## Auteur
Brother Shad
