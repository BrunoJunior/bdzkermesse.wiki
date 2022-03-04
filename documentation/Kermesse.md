Nous voilà au coeur de l'application : la gestion d'une kermesse. Après avoir créé une kermesse en reseignant sont thème, son année et le montant des tickets, nous allons voir :
 * comment l'organiser par activité  pour y renseigner des dépenses et des recettes
 * ajouter des créneaux horaires aux activités pour que les bénévoles puissent s'y inscrire
 * visualiser le bilan annuel de la kermesse et des autres actions dans l'année
 
# Création d'une kermesse [[images/add_kermesse.png]]
 Informations à renseigner :
  * Le thème de la kermesse
  * L'année
  * Le montant d'un ticket s'il y a vente de tickets
  
[[images/creation_kermesse.png]]  

Suite à cela, la kermesse apparaîtra sur la page d'accueil sous forme de petite carte :  
[[images/card_kermesse.png]]  

# Zones de la carte
La carte comporte plusieurs zone :
 1. L'année et le thème de la kermesse dans l'entête
 1. Le récapitulatif financier dans le corps
    1. Le prix d'un ticket
    1. Les recettes perçues
    1. Les dépenses effectuées
    1. La balance totale (bénéficiaire espérons le)
 1. Une zone d'actions rapides dans le pied
    1. [[images/card_kermesse_voir.png]] Visualiser le détail de la kermesse
    1. [[images/card_kermesse_editer.png]] Éditer la kermesse
    1. [[images/card_kermesse_depense.png]] Ajouter une dépense
    1. [[images/card_kermesse_recette.png]] Ajouter une recette
    1. [[images/card_kermesse_export.png]] Récupérer un export comptable
    1. [[images/card_kermesse_dupliquer.png]] Créer une nouvelle kermesse à partir de cette dernière
    1. [[images/card_kermesse_planning.png]] Visualiser le planning bénévoles

## Visualiser le détail d'une kermesse [[images/card_kermesse_voir.png]]
Cette action permet d'afficher la liste des activités de la kermesse.  
Forcément, après une création, cette liste est vide.  
La gestion des activités se passe par ici : [[Activité]]

## Édition de la kermesse [[images/card_kermesse_editer.png]]
Cette action permet de modifier les valeurs renseignées lors de la création.  
Cela se présente donc exactement sous la même forme que la création.

## Export comptabe [[images/card_kermesse_export.png]]
L'export comptable génère un fichier texte sous forme de CSV pouvant facilement être importé dans un logiciel de tableur comme :
 * Microsoft Excel (payant)
 * Google Sheets (gratuit avec inscription requise)
 * Libre Office Calc (gratuit et libre)  
 
Les champs exportés sont les suivants :
 * Date
 * Libellé
 * Débit
 * Crédit
 
## Copie [[images/card_kermesse_dupliquer.png]]
La copie ouvre la même fenêtre que la création d'une kermesse, vous devez donc renseigner les mêmes champs qu'à la création.  
Je vous entends déjà «Ça sert à quoi du coup ?» ...  
Après avoir validé la fenêtre de création, TOUTES les activités de la kermesse d'origine seront copiées elles aussi dans la nouvelle kermesse.  
Souvent, la kermesse d'une année reprend une bonne partie des activités de la kermesse de l'année précédente.  
Ça raccourcie donc énormément le temps d'initialisation d'un kermesse.
De plus, les recettes de type «Repport stock» (on verra ce que c'est plus tard) seront transformées en tant que dépenses sur les activités correspondantes dans la nouvelle kermesse.

## Nouvelle recette [[images/card_kermesse_recette.png]]
[[images/creation_recette.png]]  
Une recette est une entrée d'argent. Les valeurs à renseigner sont assez simples :
 * La date à laquelle l'argent a été récolté
 * L'activité sur laquelle cet argent a été récolté
 * Cette recette est-elle un report de stock. Si sur une activité, des achats ont été effectués mais qu'il reste du stock qui pourra être réutilisé l'année suivante, on peut reporter la valeur du stock en tant que recette. Lors de la copie de la kermesse pour l'année d'après, cette recette créera une dépense sur la même activité et pour le même montant.
 * Un libellé pour connaître l'origine des fonds
 * La somme récoltée

Une activité peut avoir plusieurs recettes.  

## Nouvelle dépense [[images/card_kermesse_depense.png]]
[[images/creation_depense.png]]  
Une dépense représente un achat effectué pour une ou plusieurs activités.  
En effet, il peut arriver qu'un même ticket de caisse (par exemple) ait servi à acheter du matériel pour deux activités différentes.  
Dans ce cas, une seule dépense doit être créée mais un découpage par activité est à effectuer.  
Voilà comment faire :
 1. Renseigner les éléments propres à la dépense
    * La date d'achat
    * Le fournisseur (où l'achat a été effectué)
    * le numéro du ticket (ou de la facture) pour plus de traçabilité
    * le montant de l'achat
    * Un commentaire si besoin pour préciser des informations utiles
    * Le membre ayant effectué la dépense (utile pour pouvoir gérer les remboursements – on verra ça plus tard). Les membres doivent avoir été crées (voir [[Membres]])
    * Le duplicata : Une photo / scan / pdf de la facture ou du ticket concerné
 1. Renseigner les activités associées
    1. Cliquer sur le bouton [[images/lier_ticket.png]]
    1. Une nouvelle zone est créée.  
    [[images/lier_activite_ticket.png]]  
    1. Par défaut le montant est initialisé avec :
        * Le montant du ticket pour la première activité associée
        * Le montant restant non attribué lors des autres associations
    1. Il faut donc y préciser l'activité concernée et le montant lié
    1. Logiquement, la somme des montants associés doit être égal au montant du ticket !
  1. Il est possible d'enlever une association avec une activité en cliquant sur [[images/dissocier_activite_ticket.png]]
