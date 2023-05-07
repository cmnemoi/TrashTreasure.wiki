# Fonctionnalités à implémenter

-  Les informations (points, bons d’achat…) sur les utilisateurs doivent être stockées dans une base de données. Lors d’une reconnexion les informations ne doivent pas être perdues :heavy_check_mark: 

- L'utilisateur doit être capable de rentrer ses identifiants pour se connecter à son compte :heavy_check_mark: 
    - Créer une entité `User` représentant un utilisateur :heavy_check_mark: 
    - Créer une vue `loginView.fxml` permettant à l'utilisateur de s'inscrire et de se connecter :heavy_check_mark: 

- L'utilisateur doit être capable de sélectionner un déchet et la poubelle où elle l’a jeté pour gagner (ou pas) des points de fidélité
  
  - Créer une entité `Bin` représentant une poubelle
  - Créer une entité `Trash` représentant un déchet déposé
  - Créer une vue `trashView.fxml` chargée d'afficher la page pour jeter des déchets
  - Créer un service `TrashService` contenant toutes les fonctions pour jeter des déchets
    - Créer une fonction `putTrashIntoBin(String trashName, String binColor, User user)` dans le `TrashService` chargée de mettre un déchet dans une poubelle
    - Créer une fonction `addFidelityPointsToUser(User user)` dans le `TrashService` chargée d'ajouter des points de fidélité
  - Créer un `TrashController` chargé de faire le lien entre le `TrashService` et la vue `trashView.fxml`
    
- L'utilisateur doit être capable d’accéder à une page pour convertir ses points en bons d’achats
  - Créer une entité `Voucher` (bon d'achat)
  - Créer un `VoucherService` chargé de contenir toutes les fonctions chargées de la conversion des points de fidélité
    - Créer une fonction `addVoucherToUser(Voucher voucher, User user)` pour donner un bon d'achat à un utilisateur

- L'utilisateur doit être capable de voir son solde de points de fidélité
  - Afficher sur toutes les pages / vues le nom de l'utilisateur et son nombre de points

- L'utilisateur doit être capable de voir ses bons d'achats et ses dépôts
  - Créer une page Mon Compte
    - Créer une page Coupons
    - Créer une page Dépôts

- L'administrateur du centre de dépôt peut consulter des statistiques sur les poubelles