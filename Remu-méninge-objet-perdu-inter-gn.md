# Analyse des besoins
À qui le produit rend service?
* Aux organisateurs de grandeur nature
* Aux joueurs de grandeur nature

Sur qui, quoi le produit agit-il?
* Les objets perdus

Dans quel but?
* Faire un suivi de l'inventaire des objets perdus
* Rejoindre le plus de monde possible
* Informer des voleurs qui se promènent d'activité en activité
* Retrouver un objet perdu

# Conception technique
* Système serveur/client web + base de donnée
* Deux acteurs: visiteur et administrateur
* Deux vue: formulaire et vue par liste avec action et filtre selon le type d'acteur

# Analyse fonctionnelle
## Acteurs
### Visiteur
Fonction : 
* Ajouter une publication d'objet perdu
* Visualiser des objets perdus
* Ajouter une note sur un objet perdu
* Proposition d'une mise à jour sur une publication d'objet perdu

### Administrateur
Hérite des fonctions du visiteur.
Fonction :
* Validation d'une publication ou d'une mise à jour. La validation va permettre d'afficher la publication.
* Modifier la liste des lieux d'événement
* Changer le status d'une publication (fermer, ouvrir, ...)
* Configurer les champs, au besoin, du formulaire

## Formulaire d'une publication
**Il faut définir l'effet selon le mode vue ou édition.**

Type des champs : 
* Sélection éditable, c'est un champs que tu peux écrire une chaine de caractère, mais tu peux aussi choisir un option qui sont des propositions.
* Sélection éditable multiple, comme sélection éditable, mais on peut ajouter plusieurs valeurs.
* Date, permet de choisir une date sur une vue de calendrier. Peut être éditer à la main.
* String, champs texte sur une ligne.
* Texte, champs texte sur plusieurs lignes.
* Image, champs pour afficher une image
* Image multiple, comme Image, mais avec une édition rapide pour plusieurs images.

Les champs : 
* Nature de l'objet (épée, armure, ...), type «Sélection éditable multiple».
* Date de l'événement au moment de la perte de l'objet, type «Date».
* Nom de l'activité, type «sélection éditable».
* Propriétaire de l'objet, type «String»
* Coordonnée pour rejoindre le propriétaire
 * Téléphone, type «String»
 * Émail, type «String»
 * Autre, type «Texte»
* Description de l'objet, type «Texte»
* Photo/Média, type «Image multiple» **Quel est la limite?**
* Description de l'événement sur la perte de l'objet, type «Texte»

Une publication a aussi un status : 
* Annulé
* Trouvé
* Perdu

## Vue en liste
On désire voir une liste des publications avec un sommaire.
* Faire du filtrage de donnée (selon le type d'objet, l'événement, la date, etc.)
* Faire une liste avec les informations sommaires
* Pouvoir cliquer sur un élément pour afficher plus d'information

# Question sur la conception
* Pour la date d'objet perdu, on mettrait habituellement la date de l'événement (qui peut se tenir sur plusieurs jours). Veut-on plus de précision?

# Proposition
* Ne pas mettre de description ou de photo lorsqu'un objet est trouvé pour motiver les voleurs, mettre le lieu physique et le type d'objet.