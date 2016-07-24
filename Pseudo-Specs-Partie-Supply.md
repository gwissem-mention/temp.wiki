# Liste des tâches pour la partie Supply

## Inscription

### Formulaire landing page
* c'est fonctionnel, rien à faire techniquement
### Etape 1 : inscription
* il faut faire comme pour l'inscription client
* on retrouve les infos du formulaire de la landing, moins les spécialités, page  moins les spécialités,pré-remplie 
### Etape 2 : votre profil
* il y a tout à faire
    * une partie du form pour les infos du supply
    * une partie du form pour la spécialité
    * un bouton pour rajouter une specialité qui affiche des nouveaux champs de spécialité
    * il doit saisir 1= < spécialité <= 2
    * sans le téléchargement

### Etape 3 : vos indisponibilités
* une grille de plages horaires fixe à afficher, chaque plage est cliquable
* click sur une plage => devient rouge => le supply n'est pas dispo sur cette plage
* on peut cliquer sur tout en même temps

## Demandes en attente
* tableau des séances à récupérer du backend : 
    * filtrée par spécialité 
    * thème 
    * zone d'intervention 
    * indisponibilité 
    * rémunération
* nombre de participants à afficher aussi
* un call to action : accepter => le mec demande à faire la séance
    * popup de confirmation
* pour les séances acceptés : un bouton `j'ai accepté` => click pour annuler la séance
    * popup de confirmation

## Calendrier ??
* finalement on ne fait pas

## Facturation

### Mode de versement
* formulaire pour l'adresse de facturation + infos bancaires

### historique des transactions
* état du paiement du mois (réglé/non réglé)
* filtrage par mois
* liste des séances faites dans le mois
    * prix de la séance (c'est le montant de la facture éditée par le supply)
    * une ligne pour la somme totale de la liste
* un call to action `upload facture`

## Paramètres 

### Profile
* cest l'étape 2 du pocess d'inscription

### indisponibilités
* c'est l'étape 3 du process d'inscription

### Paramètres de connexion
* pareil que la partie client

### Mes téléchargements
* 4 à 6 boutons d'upload qui fonctionnent pareil que l'upload d'image de profil.

### Déconnexion
* déjà fonctionnelle, il faut juste rajouter le bon lien


# Workflow
## Inscription
* on peut revenir en arrière dans les étapes d'inscription
* il faut faire pareil que dans l'inscription client
* à l'inscription il faudra créer un User et un Wallet Mangopay pou le supply

## Séances
le supply voit une liste de séances qui correspondent à ces dispos, prix, zone d'intervention et spécialités.
il peut accepter une séance, dans ce cas, il s'engage à la faire, mais elle ne lui est pas automatiquement attribuée.
Préscilia choisira manuellement dans l'admin parmis les supply qui ont accepté la séance.
elle doit le faire dans les 24h

une fois la sénce est faite, le supply peut uploder sa facture.

### Facturation
* Le tarif renseigné par le supply à l'inscription est juste indicatif, il est différent du tarif pratiqué
* rescillia se mettra d'accord avec le mec sur le tarif pratiqué
* les deux tarifs doivent être sauvegardé séparément
    * le tarif pratiqué s'affiche au suuply après l'inscription, mais il peut pas le modifié
* quand il upload les documents nécessaires, on fait le KYC (Know Your Customer) avec Mangopay
* quand c'est fait on créer un compte bancaire sur Mangopay pour le supply


### contraintes
* à la fin de l'inscription le compte du mec n'est pas actif, il faut que Prescillia l'active dans l'admin.
* tant qu'il n'est pas actif, il ne peut pas se connecter, par contre Prescillia le voit dans l'admin.
* le ne pourra pas faire sa première séance tant qu'il n'a pas téléchargé tous les documents nécessaires
* annulation de séance minimum 15 jour avant la séance
* en cas d'annulation, la séance redevient dispo et on renvoi un email aux autres supply.



# Emails : 
* email de confirmation d'inscription
    * call to action qui renvoie vers l'upload de documents
* à la création d'une séance, on notifie par mail tous les supply qui correspondent (dispo, zone, specialité, thème, sexe)
* en cliquant sur `accepter`, le supply s'engage à faire la séance, on lui confirmera à la main dans 24/48h, on lui explique ça dans une popup.
* envoie d'un email automatique à tous les prestataires qui ont "accepté" la séance / email de confirmation à celui choisi et de refus aux autres
* quand il accepte sa première séance, si le mec n'a pas encore uplodé tous les documents nécessaires, on lui envoi un mail à ce sujet
* quand il est confirmé pour une seance, email avec google calendar
* un email de relance à la veille de chaque séance qu'il doit faire